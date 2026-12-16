# Async writes and feedback: queued writes, feedback invites, push

Use this when someone asks to **make a write async** ("make the feedback async",
"don't make them wait for Dataverse", "queue the rating"), to add **feedback** or
a **rating** to a portal or app, to have officers **ask a resident for
feedback**, or to tell a resident's **phone** about it. Foundry City Council's
case feedback (`fcc` scope; fcc-portal, fcc-app, fcc-portal-terraform) is the
worked example throughout.

## The three switches (all three, or it's synchronous)

A write is queued only when **all three** hold. Turning one on changes nothing
by itself, so it's always safe to do in any order.

| Switch | Where | How |
|---|---|---|
| The route allows it | Terraform, on the table | `queued_writes = ["create"]` (or `["create", "update"]`). Provider `TrueNorthIT/dataversecontact` ≥ 1.13, Contact API ≥ 1.60.0. Shows in `GET /api/v2/{scope}/schema` as `queuedWrites` |
| The client asks | Portal / app code | SDK: `client.me.create(route, data, { queued: true })`, `update(route, id, data, { queued: true })`. Raw: header `Prefer: respond-async` |
| The deployment has a queue | API settings | `WRITE_QUEUE=redis` with `WRITE_QUEUE_URL` (Docker; the worker runs in the same container unless `CPA_ROLE=api`), or `WRITE_QUEUE=vercel` with `WRITE_QUEUE_SECRET` (32+ characters) and the `cpa-writes` queue trigger. `/health` reports `writeQueue` |

So **"make the feedback async"** means: add `queued_writes = ["create"]` to the
feedback table's Terraform and apply; send the create with `{ queued: true }`
and handle the answer as below; and check the deployment has a queue (without
one it still works, just at the old speed).

## What the API answers

```http
POST /api/v2/fcc/me/casefeedback
Prefer: respond-async
Content-Type: application/json

{ "fcc_rating": 5, "description": "Sorted the same day", "fcc_case": "a1b2c3d4-…" }
```

```http
HTTP/1.1 202 Accepted
Preference-Applied: respond-async

{ "status": "queued", "id": "3f6c1e2a-…", "data": { "activityid": "3f6c1e2a-…" } }
```

- **Checked before the 202.** Sign-in, permission, write rules (`required`,
  `min`/`max`, `max_length`, `fixed`, `allowed`) and linked records are checked
  exactly as for a normal write, so a bad write still gets its `400` / `403` /
  `404` synchronously and nothing is queued. Show those errors as usual.
- **The id is final.** The row lands with that id, usually within a second or
  two. Until then `GET` of it is a `404`. **There is nothing to poll.**
- **It fails open.** No queue, the queue unhealthy, or no answer in 200 ms: the
  write is made at once and the answer is the usual `201` (or `200`) with the
  record plus `"status": "written"`. **Handle both 202 and 201.**
- What can still fail after the 202 is Dataverse itself (a plugin refusing the
  row, an outage longer than the retries). The client isn't told; retries run
  for up to a day.
- **Never queued:** a create with nested child records, a batch invite step,
  and MCP `answer_invite`.
- Queued **updates** to the same row may land out of order. Queue an update
  only where the last word doesn't matter (a rating, a "seen" flag), not a
  status the next write depends on.

## Client pattern: say "Sent" at once, don't let a refetch take it back

From `fcc-portal/src/hooks/useCaseFeedback.ts` and `fcc-app/src/features/case/feedback.ts`
(TanStack Query):

```ts
const QUEUED = { queued: true } as const;

export function useGiveFeedback(caseId: string) {
  const qc = useQueryClient();
  const key = ['casefeedback', caseId];
  return useMutation({
    mutationFn: (f: { fcc_rating: number; description?: string }) =>
      client.me.create('casefeedback', { ...f, fcc_case: caseId }, QUEUED), // 202 or 201: both fine
    onMutate: async (f) => {
      await qc.cancelQueries({ queryKey: key });
      const before = qc.getQueryData(key);
      // Optimistic row: the real one isn't in Dataverse for a second or two.
      qc.setQueryData(key, (rows: Feedback[] = []) => [{ activityid: 'pending', ...f }, ...rows]);
      return { before };
    },
    onError: (_e, _f, ctx) => qc.setQueryData(key, ctx?.before), // 400/403/404 came back synchronously
  });
}

// The list: a long staleTime, so a refetch straight after the 202 doesn't drop the optimistic row.
useQuery({ queryKey: key, queryFn: …, staleTime: 60_000 });
```

- Mark the card "Submitted" from the click, not from a refetch.
- Map `400 validation_failed` (the field and rule are in the error body), `403`
  and `404` to messages. Anything else is the API's problem, not the resident's.
- Show the feedback card only where it makes sense (FCC: resolved cases,
  `statecode === 1`) and only when `whoami` holds the create permission
  (`casefeedback:create`).

## Asking for feedback: an invite, answered async

An officer (or a plugin) asks a resident for feedback with a **create invite** on
the parent record, whose target is the feedback route:

- **Route:** `invites = ["create"]` on the feedback table (as well as
  `queued_writes`), and `invite_url` on the scope's permissions sync.
- **Sending, from Dataverse:** the `cpa_SendInviteEmail` action (role *Portal
  Invite Sender*) with `Scope`, `Table`, `Route` = the parent route (`case`),
  `RecordId`, `Operation = create`, `Target` = the feedback route
  (`casefeedback`), `ToContactId`, `Subject` / `Body` / `Message`,
  `ExpiresInDays`, optionally `FromQueueId`. `cpa_CreateInviteLink` returns the
  link instead of emailing it. FCC sends it from a plugin when a case is
  resolved (`CaseResolvedFeedback`), skipping when feedback exists already or an
  unused invite is still waiting.
- **From one no-reply queue:** call the action as SYSTEM
  (`factory.CreateOrganizationService(null)`) with `FromQueueId`. As SYSTEM
  the queue membership check is skipped and `FromQueueId` is required
  (solution 2.15.1.2+); anyone else must be a member of the queue ("You can
  only send from a queue you're a member of."). The queue needs an email
  address and a mailbox. The C# is in the CPA's `docs/SETUP-INVITES.md`,
  "Calling the actions from your own plugin or Custom API":

  ```csharp
  var asSystem = factory.CreateOrganizationService(null);
  asSystem.Execute(new OrganizationRequest("cpa_SendInviteEmail")
  {
      ["Table"] = "incident", ["RecordId"] = caseId,
      ["Operation"] = "create", ["Target"] = "casefeedback",
      ["ToContactId"] = customerId, ["FromQueueId"] = noReplyQueueId,
      ["Subject"] = "How did we do?", ["ExpiresInDays"] = 14,
  });
  ```
- **Answering by link:** `POST /{scope}/invite/{parentRoute}/{id}/{feedbackRoute}`
  with `X-Invite-Token` and `Prefer: respond-async`. The body is only the
  feedback columns; the parent is forced to the invite's record. The link is
  spent at once (a second use is `409 invite_used`) and the row lands in the
  background.
- **Answering signed in (API 2.4.0):** `GET /{scope}/me/invites` lists the
  resident's open invites; answer one with `X-Invite-Id: <id>` plus the
  resident's Bearer token, in place of the link's token, with the same
  `Prefer`. FCC's app answers feedback invites from the case's feedback card
  (and keeps them out of its "Needs your reply" list).
- **Gotcha: invite creates aren't bound to the resident.** `create_default`
  doesn't bind on a child created through an invite, so the row has no contact
  and won't show in the resident's `me` list. Fill it in Dataverse: FCC's
  PreOperation plugin copies the case's customer into `fcc_contact`.
- A used invite records what it made in `cpa_resulttable` / `cpa_result`
  (solution 2.11.0.0+), so a flow can follow the feedback row.

## Telling their phone (API 2.5.0+, solution 2.13.0.0)

When an invite is created for someone, the API pushes to the phones they
registered: "We need something from you", with the case reference.

- **App:** on each launch while signed in, `POST /{scope}/me/push-devices`
  `{ platform: "ios" | "android", token }` (SDK `me.registerPushDevice`); on
  sign-out `POST /{scope}/me/push-devices/remove` `{ token }` (always 204). A
  `501 push_not_configured` means this deployment doesn't send for the scope;
  ignore it. `501 push_not_installed` means the customer's Dataverse needs
  solution 2.13.0.0.
- **Deployment:** APNs and/or FCM keys per scope (`{SCOPE}__APNS_KEY`,
  `_KEY_ID`, `_TEAM_ID`, `_TOPIC`, `_ENV`; `FCM_SERVICE_ACCOUNT`), the invite
  webhook registered in Dataverse on `cpa_apiinvite` with `INVITE_HOOK_SECRET`,
  and outbound HTTPS to Apple / Google. Registrations expire after
  `PUSH_DEVICE_RETENTION_DAYS` (default 270).
- The tap opens the invite in the app (`{ type: "invite", inviteId, scope }`),
  which answers it with `X-Invite-Id`.

## Recipe: an async feedback route for a new scope

1. **Dataverse:** a feedback table with a required rating (whole number), a
   comment, and lookups to the parent and the contact. An **activity** regarding
   the parent puts feedback on the record's timeline for free; turn on its UI
   visibility (a table made through the Web API has `IsVisibleInMobileClient`
   off, and the timeline silently drops it). If officers will send invites, add
   a PreOperation plugin that fills the contact from the parent.
2. **Terraform** (`create-portal-terraform` skill, "Async feedback" pattern): the
   table route with `contact_join_step`, `parent_table`, `create_default` for
   the contact, write rules, `queued_writes = ["create"]`, `invites = ["create"]`
   if officers ask for it. Grant `<route> = ["me", "create"]`. An activity that's
   completed needs `filters = ["statecode ne 2"]`, or it disappears from lists.
3. **Deployment:** a write queue (above). Optional: push keys and the invite
   webhook.
4. **Client:** the pattern above, for the portal and for an invite page.
5. **Prove it:** the create answers 202 with `Preference-Applied: respond-async`,
   the row appears within seconds, and a bad rating (`0`, `6`) is still a
   synchronous `400`.

Optional: a read-only aggregate route over the same table at the `all` tier,
publishing only the rating and a grouping column, for averages
(`GET /{scope}/all/aggregate/{route}?aggregate=count,fcc_rating:average&groupBy=fcc_service`).
FCC's `servicerating` does this.
