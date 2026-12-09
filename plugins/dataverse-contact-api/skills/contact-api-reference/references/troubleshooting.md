# Triage

## Start with `whoami`

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v2/$SCOPE/me/whoami" | jq
```

It is the single best diagnostic on the API, because it is deliberately
tolerant: it answers 200 wherever it possibly can, and tells you three things at
once — whether the token is valid, whether a contact was found, and what
permissions resolved.

| `whoami` says | Conclusion |
|---|---|
| `401` | The token is bad. Nothing else is worth checking yet |
| `200`, `dataverseContact: null` | Token fine, no contact matches the email claim. `/me` and `/team` will 404 |
| `200`, contact present, `permissions: []` | Authenticated, authorised for nothing — almost always missing published defaults |
| `200`, contact present, permissions look right | The problem is the specific route, the join, or the query |

Do not skip this step to go straight to the failing call. Half the failure modes
below are indistinguishable from each other at the call site and obvious in
`whoami`.

## The triage table

| Symptom | Cause | Fix |
|---|---|---|
| `401 Missing or malformed Authorization header` | No `Bearer` prefix, or no header at all | Check the client is attaching the token, not just acquiring it |
| `401 Token has expired` / `Invalid token` / `Token validation failed: …` | Wrong audience, wrong issuer, or an **ID token sent instead of an access token** | Compare the token's `aud`/`iss` with `idp_audience`/`idp_issuer` from `/.well-known/oauth-protected-resource` |
| `401 Token does not contain an email claim` | The IdP is not emitting `email` in access tokens | Fix claims mapping on the app registration, or set the scope's `OIDC_EMAIL_CLAIM` |
| `403 Missing required permission: <subject>` on **every** route including reads | The scope has **no published `defaults.json`** | Publish defaults. In Terraform, apply `permissions_sync` |
| `403 Missing required permission: <something>` naming a subject that is not the route you called | The route declares a `permissionGroup`, so its subject is the group name | Grant the string in the message. Confirm with the `permission` field on `/{scope}/schema` — see `permissions.md` |
| `403 Missing required permission: <subj>:write:team` | You hold `<subj>:write`, which is tier `me` and never implies `team` | Grant `<subj>:write:team` explicitly — see `permissions.md` |
| `403` that persists after a grant | The 5-minute permission cache | Wait it out. Confirm with `whoami`, which shows the resolved list |
| A grant that appears to do nothing at all | A misspelled operation — an unknown one is absorbed into the subject silently | Check it against `write` / `create` / `lookup` / `invoke` |
| `404 No Dataverse contact found for …` on `/me/*` and `/team/*`, while `/all/*` works | Authenticated with no matching **active** Dataverse contact | Check `contact.emailaddress1` against the sign-in email, and that the contact is active (API 1.24.0 and later ignore inactive contacts) — see `auth.md`. The message ends with the email, so match on the prefix |
| `403 Your access was withdrawn by an administrator…` (`code: "access_withdrawn"` from API 1.27.0) | Every contact for the signed-in email is inactive (API 1.24.0+) | Intended. To restore access, an administrator reactivates the contact in Dataverse |
| `403 Your account isn't set up for online access…` (`code: "contact_not_enabled"`) | The contact exists but fails the scope's `contactFilters` (API 1.27.0+) | Intended. Set the column the filters check on the contact, or loosen the scope's filters — see `auth.md` |
| A contact isn't marked as a portal user / last visit not updated / no External ID row | Portal events write after the response and never fail the request, so the portal sees nothing | Look for `PortalEventFailed` and `PortalEventSkipped` in the deployment's App Insights — see `events.md` |
| `400` with `code: "events_invalid"` saving defaults or applying `permissions_sync` | An event names a table or column the scope's Dataverse doesn't have, or a value the column can't take | The message names each column. Fix the name, or add the column in the customer's solution first — see `events.md` |
| `403 App-only tokens aren't accepted on scope '…'` | A client-credentials token on the data plane (API 1.24.0+) | Sign in as a person. A deployment that really serves machines sets `{SCOPE}__ALLOW_APP_TOKENS=true` |
| `403 This token wasn't issued for the '…' permission` | The scope requires a delegated permission (`{SCOPE}__OIDC_REQUIRED_SCOPE`) and the token lacks it — often an ID token sent instead of an access token | Request an access token for the API's scope, e.g. `api://<api-app-id>/access_as_user` |
| `403 emailaddress1 is the address this contact signs in with…` | An update changed a contact's `emailaddress1` (API 1.24.0+) | Don't send it, or send the stored value. Make the field read-only on the route. Staff change sign-in addresses in Dataverse |
| `Something went wrong. If it keeps happening, quote correlation id …` | An error the API didn't raise itself — usually Dataverse's — hidden from the caller (API 1.24.0+) | Look the correlation id up in the API's logs; the full error is there |
| `404 Table "X" does not support /me access. Use /all/X instead.` | The route declares no contact join path | A configuration fact, not a permission. No grant will change it |
| `404 No company account is available for team access…` | No account on the contact, or no `X-Company-Id` selected | The message names both models; supply whichever input is missing |
| `404` on one `{id}` that you know exists | The row exists but the join does not reach you at that tier | Try the same id at `team`, then `all`. If `all` finds it, it is a join question, not a data question |
| `503 File downloads aren't set up on this deployment.` (`code: "downloads_not_configured"`) | The deployment has no download storage (API 1.31.0+). Listing files still works | Set `DOWNLOADS_STORAGE_ACCOUNT_URL` and grant the API's identity Storage Blob Delegator + Storage Blob Data Contributor |
| `404 Table "X" has no files.` | The route doesn't declare `files` | Declare it on the table. `/schema` shows `files: true` where it is |
| `404` on `…/files/{fileId}/link` for a file you can see in Dataverse | The file isn't on that row, or the row isn't the caller's at that tier | List `/{table}/{id}/files` and use a `fileId` from there. A note's `fileId` is the note id |
| `413 The file is larger than the … download limit` | Over `DOWNLOAD_MAX_BYTES` (25 MB default) | Raise it on the deployment, or have staff send the file another way |
| A download link that answers 403 `AuthenticationFailed` | It expired (5 minutes by default) | Request a fresh link on click; never keep one |
| `400` with `code: "invalid_api_version"` | The `Accept` header names an `api-version` that isn't `major` or `major.minor` (`latest`, `2.6.1`) (API 2.6+) | Send `api-version=2.6`, or leave it out for the deployment's default. The SDK sets it itself |
| `400 Invalid pagination state. Use the cursor from 'page.next'…` | A `skip` without a cursor | Take the cursor from `page.next`; there is no offset paging |
| Page 2 returns rows page 1 filtered out, or is missing fields page 1 had | Before API 1.24.0, `page.next` carries only `top`, `cursor` and `orderBy` | Upgrade. Until then, rebuild each page's URL from the cursor plus your page-1 query — see `querying.md` |
| `414 URI Too Long` a few pages into a list, or page 2 of a lookup ignores `search` | The client appends its own query to `page.next`, which already carries it. Up to API 1.25.0 every repeat was echoed back, so the URL grew each page | Follow `page.next` as given. Don't append to it |
| `400` with `code: "validation_failed"` on a create or update | The route's write rules (API 1.58.0): a value outside `allowed`, a different value for a `fixed` field, a missing `required` one, or a length or range | Read `body.errors` (`field`, `rule`). The rules are on each field in `/{scope}/schema?table={table}`. A rule that's wrong is changed in the scope (Terraform), not worked round in the client |
| `409 upload_library_not_found` / `upload_library_ambiguous` on an upload start | The route's `upload.allowed.library` matched none, or more than one, of the record's libraries | Check the record's folders (list its documents with `library`), then the pattern. A pattern never makes a folder; one exact name does |
| `400 Cannot filter by unknown field …` | A misspelled field in `select` / `filter` / `orderBy` / `expand` | Take the "did you mean" suggestion, or list the real fields with `/{scope}/schema?table={table}` |
| `400 Operator 'contains' is not valid for choice field …` | Wrong operator for the field's type | The message names the allowed set |
| `405 Method not allowed` on a create | `POST` to `team` or `all` | Create is `me`-only. Do not read `Access-Control-Allow-Methods` — it advertises the POST the route just refused |
| `405 Public access is read-only` | `POST /public/{table}` on a table that does not set `publicCreate` | Not fixable from the client. Public create is a per-table opt-in — see `routes.md` |
| `405 Lake-backed tables are read-only` | Any write on a lake-served route | Not fixable from the client |
| `405 Custom API "X" is a function — use GET, not POST` | Wrong verb on `/{tier}/actions/{name}` | `GET` for functions, `POST` for actions |
| `401` on `/public/actions/{name}` | The API isn't published on `public`, and `client.public` never sends a token | Call it on its tier — `client.me.invokeFunction` / `invokeAction` (SDK 1.26.0+), or `fetch` with a bearer token. Don't make the API public to get round it |
| `404 Custom API "X" is not available on the {tier} tier` | The definition's `tiers` doesn't list the tier in the URL | Call it on a tier it lists (`/{scope}/schema` and `openapi.json` show them), or add the tier to the definition |
| `404 Record … not found or does not belong to you` from `/{tier}/actions/…` | The record in the path isn't the caller's at that tier — or doesn't exist | Same diagnosis as a `404` on `/{tier}/{table}/{id}`: try the id at `team`, then `all` |
| `400 … acts on a record — put its id in the URL` / `doesn't act on a record — drop the id from the URL` | The record id is missing from the path, or sent to a caller-scoped API | The id goes in the path (`recordId` in the SDK), never the body |
| `400 '<path>' is set from the record in the URL; the request named a different record there` | The body carries a record id (or, on a `recordKey` API, a reference number) at the API's `recordIdPath` that differs from the path's | Drop it from the body — the server writes the path's record there |
| `400 Record ID must be a GUID: 'CAS-…'` from `/{tier}/actions/…` | A reference number in the path of an API whose target has no `recordKey` | Send the GUID, or add `recordKey` to the definition's target (needs an alternate key on the column) |
| `500 Custom API "X" is misconfigured: "<column>" isn't an active alternate key …` | The definition's `recordKey` column lost its alternate key (or its index isn't Active) | Restore the key in Dataverse; until then the API refuses every call rather than risk acting on the wrong record |
| `409 Record … has no <column>` | A `recordKey` API reached a record whose reference column is empty | Not fixable from the client — the record needs its reference number |
| `400 … recordKey … isn't an active alternate key` when publishing | No single-column alternate key on that column, or its index is still building / failed | Add the key (maker portal: *Tables → <table> → Keys*), wait for Active, apply again |
| `400 … fixedParameters.<param> must be …` / `the default for "<param>" must be …` when publishing | The value doesn't suit the parameter's type (API 1.30.0+): `true`/`false` for boolean, a whole number for integer/picklist, a number for decimal/float/money, an ISO 8601 string for datetime, a GUID string for guid, a list of strings for stringArray | Fix the value's JSON type, e.g. `false` not `"false"` |
| `400 … can't be set in the definition: a <type> parameter names records` when publishing | A fixed value or default on an `entity` / `entityReference` / `entityCollection` parameter | Record parameters come from the URL (`target.recordIdPath`) or the caller (`callerParameters`), never config |
| `400 … can't be both the record and a fixed parameter` / `… both a caller parameter and a fixed parameter` / `… can't have a default` when publishing | `fixedParameters` (or a `default`) on a parameter the server already fills, or a fixed parameter that also has a default | Remove the duplicate; the server fills those itself |
| `400 … sets fixedParameters without tiers` when publishing | `fixedParameters` on a legacy definition | Add `tiers` |
| `400 … the definition says <field> is …, but Dataverse has …` when publishing | The definition states `isFunction`, `bindingType` or the bound table differently from Dataverse's `customapis` row | Leave those fields out — they're read from Dataverse |
| `400 … isn't in Dataverse's customapis table … must say isFunction and bindingType` when publishing | A built-in message or classic action, which Dataverse doesn't list in `customapis` | Declare `isFunction` and `bindingType` (and `boundEntitySetName` or a `target` if bound) |
| `400 … is bound to "<table>" in Dataverse, but its target table … is …` when publishing | The `target` is a route on another table than the one the API is bound to | Point `target.table` at a route on the bound table |
| `500 Custom API "X" is misconfigured: …` | The definition points at a target table that isn't published, isn't the bound table, or lacks the contact / account path for the tier. Nothing reached Dataverse | Fix the definition; the message names the problem |
| `Deprecation: true` on a custom API response | A signed-in call on `/public/actions/{name}` to a definition without `tiers` — the tier came from the caller's highest grant | Call `/{tier}/actions/{name}` (the `Link` header names it), and give the definition `tiers` |
| `test-query --tier me` with a contact id that matches nobody returns rows | The route isn't filtering by caller — usually a `fetchXml` template without `{{contactid}}`, which replaces the join path | Fix the route before anyone uses it. See `security.md` |
| Sign-in fails at the Microsoft page, never reaches the app | `AADSTS50011` — redirect URI mismatch, usually a trailing slash | Make the app registration and the client config byte-identical. No trailing slash |
| A list returns `200` and **zero rows**, no error | The join path does not reach any rows | See below — this is its own diagnosis |
| Only 100 rows come back when you asked for 500 | `top` is clamped to 100 silently, not rejected | Page with `page.next`, followed as given |
| `_label` fields missing | `X-Data-Source: lake` — lake-backed routes get no label enrichment | Read the raw value, or serve the route from live Dataverse |

## The empty list: two very different failures

An empty `me` list is ambiguous, and the distinction matters:

| What you see | What it means |
|---|---|
| `200`, `data: []`, **no error at all** | The query ran. Dataverse was asked, correctly, and answered nothing. The **join field is wrong** — `contactJoinPath` points somewhere that does not reach this caller's rows. The API is behaving exactly as configured; the configuration is what is wrong |
| A Dataverse error surfaced through the API | The **join config is malformed** — a column that does not exist, a bad relationship name, a broken navigation property. The query could not even be built |

A clean empty list is not "no data". Prove it by asking at `all`: if `all`
returns rows and `me` does not, the rows exist and the join is the problem. If
`all` is also empty, there genuinely is nothing there.

Once you suspect the join, verify it without a portal:

```bash
contact-admin tables test-query <route> --tier me --contact-id <guid>
```

That runs the configured join for a specific contact and shows what comes back —
far faster than round-tripping through a UI and a sign-in. See `admin.md`.

## 403 or 404 — which question are you answering

They are never the same fix:

- **403 is about the permission list.** The route refused before it looked at
  any data. Change what the caller is granted.
- **404 is about the join.** The caller was allowed to ask; the row did not
  reach them, or no contact resolved at all. Change the join path, or the
  contact record.

Widening a permission to fix a 404 makes the portal less safe and leaves the bug
in place.

## Headers worth logging

| Header | Read it when |
|---|---|
| `x-correlation-id` | **Always.** Present on every response; it is what support needs to find your request in the logs |
| `X-Cache: HIT\|MISS` | A response looks stale. Note this header only appears when the response cache is enabled, which it is **not** by default — its absence is not evidence of a cache miss |
| `X-Data-Source: lake` | Data is behind live Dataverse, or `_label` fields are missing |
| `X-Deprecated-Field` | Any time — free warning of a future break, in `old=>new` form |

## Probing a deployment

`/health` and `/cache-stats` exist **only on the container deployment**, not on
Vercel serverless. A monitor pointed at `/health` will show a healthy Vercel
deployment as down.

Use this instead, everywhere:

```bash
curl -sf "$API_URL/api/v2/$SCOPE/schema" > /dev/null && echo up
```

No credentials, present on every deployment, and a 200 additionally proves the
scope's configuration loaded — which a generic health check would not.
