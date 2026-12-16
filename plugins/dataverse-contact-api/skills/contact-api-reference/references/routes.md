# The route surface

Everything the API serves, what it needs, and what it gives back. The common
data routes are in `SKILL.md`; this file is the rest, plus the response
contract.

## Data routes

Base: `/api/v2/{scope}/{tier}/…` where `{tier}` is `me`, `team`, `all` or
`public`.

| Route | Verbs | Notes |
|---|---|---|
| `/{table}` | `GET`, `POST` | `POST` is `me`-only, **plus** `public` on a table that sets `publicCreate`. `team` and `all` are always a 405 |
| `/{table}/{id}` | `GET`, `PATCH` | No `DELETE` — the handler does not implement one |
| `/lookup/{table}?search=` | `GET` | Type-ahead. Returns a trimmed shape for pickers, not full rows |
| `/aggregate/{table}?aggregate=count&groupBy=` | `GET` | Counts by a grouping field |
| `/changes/{table}?deltaToken=` | `GET` | Delta query, on routes with change tracking published |
| `/actions/{name}[/{id}]` | `GET`, `POST` | Custom APIs, on the tiers each API lists. See below |
| `/{table}/{id}/files` | `GET` | The files on a row, on tables with `files` (API 1.31.0+). Names, types, sizes — never content. Not on `public` |
| `/{table}/{id}/files/{fileId}/link` | `POST` | A 5-minute read-only download URL for one file. See below |

The `public` tier serves list, single record and actions only — no lookup, no
aggregate, no changes.

### `public` is read-only, with one opt-in

A table that sets `publicCreate: true` accepts an **unauthenticated**
`POST /public/{table}`. No token, no contact resolution, no permission check —
the handler skips the whole auth pipeline for that one case. It is a deliberate
per-table decision (`public_create` in Terraform, `publicCreate` in a schema
definition), and it should be set only on tables whose rows anyone on the
internet may create.

With no caller, nothing caller-shaped applies: `createDefaults` bind nothing,
and lookup values are not checked against anyone's rows. The anonymous caller
sets every writable field, lookups included, and the 201 echoes the row through
`defaultSelect`. It does not require `publicRead`, and the API does no rate
limiting of its own — see `security.md`.

Everywhere else `public` writes are a 405 `Public access is read-only`.

### Custom APIs: `/{tier}/actions/{name}[/{id}]`

A scope can publish Dataverse custom APIs — and Dataverse's own messages, such
as `CloseIncident` or `ExpandCalendar` — as routes. Each answers on the tiers
its definition lists, and **the URL picks the tier**: a caller holding
`{name}:invoke:all` who calls `/me/actions/…` is checked as `me`.

| Tier | Send | Permission | The record is checked against |
|---|---|---|---|
| `public` | nothing | none | nothing — anyone may call it |
| `me` | bearer token (+ `X-Company-Id`) | `{name}:invoke` | the caller's contact |
| `team` | bearer token (+ `X-Company-Id`) | `{name}:invoke:team` | the selected company's account |
| `all` | bearer token | `{name}:invoke:all` | the target's filters only — it must exist |

A tier the API doesn't list is a 404. The permission subject is the API's own
`requiredPermission` subject, by default its route name; grants obey the usual
implication (`invoke:all` → `invoke:team` → `invoke`) — see `permissions.md`.
`me` and `team` need a resolved contact; `all` resolves one best-effort, as
`/all` does for tables.

**`GET` invokes a function, `POST` invokes an action**, and the handler checks
this before anything else. Getting it the wrong way round is a 405 that names
the right verb:

```
Custom API "expand-calendar" is a function — use GET, not POST
```

Functions take their inputs in the query string, actions in a JSON body. The
response is always `{ "apiType": "function" | "action", "data": {…} | null }`.

**The record goes in the path, never the body.** Which record an API acts on —
and how that's checked — depends on its definition's shape:

| Shape | The id in the path | Definition carries |
|---|---|---|
| **Bound** to a record | the record Dataverse runs the API on (`incidents({id})/Microsoft.Dynamics.CRM.X`) | `target` = a route on the table Dataverse binds it to |
| **Unbound, on a record** | written into the parameter `target.recordIdPath` names | `target` + `recordIdPath` |
| **Unbound, caller-scoped** | none — a path id is a 400 | `callerParameters` (`contactId` / `accountId`) filled from the token |

A definition doesn't say whether the API is a function, or bound, or to which
table: that is read from Dataverse's `customapis` table when the definition is
saved, and a definition stating it differently is refused. Only built-in
messages (`CloseIncident`, `ExpandCalendar`) and classic actions, which aren't
in `customapis`, declare `isFunction` / `bindingType` themselves.

`target.table` names a published route, and the check then follows that route's
own contact and account paths (multi-hop and reverse joins included) plus its
filters. An inline target (`dataverseTable`, `primaryKey`, `contactColumn`,
`accountColumn`) covers a table that isn't a route.

For an unbound API the server overwrites whatever the client sent at
`recordIdPath` with the path id, in the shape the parameter needs — a raw guid,
an action's `{ "@odata.type": "Microsoft.Dynamics.CRM.incident", "incidentid": … }`,
a function's parameter alias, or `"/incidents({id})"` for an `…@odata.bind`
field. If the body named a *different* record there, the call is a 400.
`callerParameters` are overwritten the same way, silently.

**A record can be named by its reference number (API 1.29.0+).** When the
definition's target sets `recordKey` (e.g. `"ticketnumber"`, or a custom
column like `lcc_caseref`), the path segment may be that value or the GUID:
`POST /api/v2/lcc/me/actions/add-case-note/CAS-01234-X1Y2`. The server finds
the record in the same query that checks it is the caller's, so someone
else's reference number is a 404 like their GUID. It then writes what it read
from that record: the reference number into a `string` parameter, and the
GUID into a `guid` / `entityReference` parameter or as the bound record. The
column must carry an active single-column alternate key in Dataverse, or
saving the definition is refused (and a call fails closed with a 500 if the
key is later removed). In the SDK it is still `recordId`.

**A definition can supply plain values too (API 1.30.0+).** A request
parameter's `default` is sent when the client leaves it out; the client can
still send its own. The definition's `fixedParameters`
(`{ "IsPrivate": false }`) are always sent and **overwrite** what the client
sent, silently, like `callerParameters`. Both apply on every tier, `public`
included, and a required parameter that is fixed or defaulted needn't be sent.
`openapi.json` leaves fixed parameters out of the request and says "Always
sent as: `IsPrivate` = `false`"; a defaulted one shows an OpenAPI `default`.
So a client sending a fixed parameter is harmless but pointless: drop it.

```http
POST /api/v2/default/me/actions/close-incident/{caseId}
{ "IncidentResolution": { "subject": "Resolved online" }, "Status": 5 }
```

The checks, in order: the API exists (404) and the verb fits (405); the tier is
listed (404); the path id is a GUID, present when the API acts on a record and
absent when it doesn't (400); auth and the tier's permission (401 / 403); the
record belongs to the caller for that tier (404 — the same answer whether it is
someone else's or doesn't exist); required parameters are present after the
server has filled its own (400). A definition the save rules should have caught
— its target table unpublished, or not the bound table — fails closed with a
500 before anything reaches Dataverse.

**Definitions published before tiers existed** (no `tiers` field) keep working.
`publicInvoke: true` means `public`. A signed-in call on
`/public/actions/{name}` still works for them, taking the tier from the caller's
*highest* grant and applying the old `ownershipCheck`, but it is deprecated:
the response carries `Deprecation: true` and a `Link` to the tiered URL. The
same API also answers on `/{tier}/actions/{name}` — `me` if its
`ownershipCheck` has a `contactColumn`, `team` if it has an `accountColumn`, and
`all`.

In the SDK, `client.me` / `client.team` / `client.all` `.invokeFunction` /
`.invokeAction` call the tier's route with the token (SDK 1.26.0 and later);
`client.public` sends none. MCP has `invoke_custom_api`. See `sdk.md`.

### Files: `/{table}/{id}/files` (API 1.31.0+)

A note's attachment (`annotation.documentbody`) and an email's attachments
(`activitymimeattachment.body`) are files. The API never returns their
content. On a table that declares `files`:

```
GET  /{tier}/{table}/{id}/files               → { data: [{ fileId, fileName, mimeType, size }] }   (api-version 2.6+)
POST /{tier}/{table}/{id}/files/{fileId}/link → { url, expiresOn, fileName, mimeType, size }
```

- The permission is the one for reading the row on that tier, and the row must
  be one the caller can see there. A file is reached **only through its row**:
  a `fileId` from somebody else's email is a 404, the same as a missing one.
- The link is a read-only SAS for one blob, HTTPS only, valid until `expiresOn`
  (5 minutes by default). The browser downloads from Azure Storage with
  `Content-Disposition: attachment`, so the file never runs in the portal.
- `413` means the file is over the deployment's limit (25 MB by default).
  `503` with `code: "downloads_not_configured"` means the deployment has no
  download storage; listing still works.
- A note is its own file, so its `fileId` is the note id. On a table with
  `files`, the content column is not a field: `select=documentbody` is a 400.
- `/schema` marks these tables with `files: true`.
- Before API 2.6, or without `api-version` 2.6 or later, the list is in `value`
  instead of `data`, with `Deprecation: true`. The SDK (2.6+) asks for 2.6 and fills
  both. Read `data`. See "API versions" below.

**The `emails` route** (bundled `default` scope) lists sent and received emails
where the contact is the sender or a To/CC/BCC recipient. It matches on the
email's activity parties, not on Regarding, so an internal email that staff
filed against the contact doesn't appear. Its attachments come through
`/emails/{id}/files`. The older `contactemails` / `caseemails` routes match only
open (draft) emails, and match on Regarding: don't build on them.

### Documents: `/{table}/{id}/documents` (SharePoint, API 1.34.0+)

A record's SharePoint folder is served **like a child table of the record**.
It has fields, declared columns, fixed filters and its own permission. Create
is an upload. Files never go into Dataverse: SharePoint is the store.

```
GET  /{tier}/{table}/{id}/documents[?folder=Photos&filter=…&orderBy=…]   → one folder level
POST /{tier}/{table}/{id}/documents/{documentId}/link                    → short-lived download URL
POST /{tier}/{table}/{id}/documents/uploads          { name, size, contentType, folder? }  → { uploadId, url, method, headers }
PUT  <url>  (the bytes, with exactly those headers, no Authorization)
POST /{tier}/{table}/{id}/documents/uploads/{uploadId}/complete         → { data: <the new document> }
```

- **Complete answers in `data`** (2.1.0), as a created row does; before 2.1.0 the document came
  back bare. The SDK's `uploadDocument()` / `completeDocumentUpload()` resolve to the document
  either way. `id` is SharePoint's (a Graph drive item id), not a Dataverse GUID.

- **Fields of every document:** `id`, `name`, `library` (1.48.0), `folder`,
  `isFolder`, `mimeType`, `size`, `createdon`, `modifiedon`, plus the route's
  declared library columns (`ShowOnPortal`, `Source`, `Title`…). `library` and
  `folder` are ordinary fields: filter on them like any other.
- **Permission:** the documents' own subject (e.g. `casedocuments`, `:team`,
  `:all`), not the record's. Reading the case doesn't list its files. Upload
  needs `casedocuments:create` at that tier.
- **Fixed filters** (e.g. `ShowOnPortal eq true`) always apply, so an officer
  decides what a citizen sees.
- **Fixed values on every upload** (`documents.upload.columns`): declared
  columns (`Source: "Resident"`), and since 1.48.0 the two fields that say
  **where** the file goes. `folder` is a folder below the record's folder (a
  caller can't then send their own `folder`: 400). `library` is the library's
  URL name. The caller can't send or change any of them.
- **Several libraries (1.48.0):** a record can have folders in more than one
  library, and the list merges them. Each row's `library` says which. An
  upload goes to the record's folder in the fixed (or an invite's) library,
  made the way Dataverse makes one if there is none; with no library named, it
  goes to the record's first folder. **Every library needs the route's
  declared columns.** A fixed column missing there gives a 503 and the file is
  deleted again.
- **Allowed libraries and folders (1.58.0):** `upload.allowed.library` /
  `.folder`, names or `*` patterns. A signed-in upload (no preset library)
  goes to the record's **one** folder in a matching library, not its first:
  none is a 409 `upload_library_not_found`, several a 409
  `upload_library_ambiguous`, answered at upload start. A folder is made only
  for one exact name. `/schema` `documentsUpload.allowed` shows both lists.
- A file never overwrites another (SharePoint renames a clash). Limits:
  `upload.maxBytes` (default 10 MiB, capped by the deployment), allowed
  `extensions`, and never executables.

### Invite links: `/{scope}/invite` (API 1.37.0+)

A link that lets whoever holds it do **one thing, once**, with no account:

| `operation` | Does | Used at |
|---|---|---|
| `create` | Log a new row, or add a child row under a record (e.g. a **note** on a case) | `POST /{scope}/invite/{route}` · `POST /{scope}/invite/{route}/{id}/{child}` |
| `update` | Change the named `fields` of one row | `PATCH /{scope}/invite/{route}/{id}` |
| `upload` | Upload one document to a record (the three upload steps above) | `POST /{scope}/invite/{route}/{id}/documents/uploads` … `/complete` |
| `invoke` (1.47.0) | Run one custom API action | `POST /{scope}/invite/actions/{name}[/{id}]` |

- **The token** travels in the `X-Invite-Token` header, never the path. The
  scope's `inviteUrl` puts it in the link's fragment: `…/invite#token={token}`.
- **Describe first:** `GET /{scope}/invite` returns the operation, route,
  record (its lookup fields, e.g. the case number), child, the officer's
  message, expiry, `requiresSignIn`, the `fields` to ask for, the preset
  `values`, upload limits, or an action's `parameters`.
- **Sending:** `POST /{tier}/{route}[/{id}]/invites` needs `<subject>:invite`
  **plus** the permission to do it yourself (`write`, `create`, or the
  documents' `create`) at that tier. Also: the admin endpoint, MCP
  `create_invite`, SDK `createInvite(…)`. From Dataverse, officers and flows
  use the actions `cpa_SendInviteEmail` (sends the email, on the record's
  timeline) or `cpa_CreateInviteLink` (returns the link). Those need the role
  *Portal Invite Sender*. `FromQueueId` sends from a queue the caller is a
  member of. A customer's plugin that calls the action as SYSTEM
  (`CreateOrganizationService(null)`) may send from any queue and must name
  one (solution 2.15.1.2); *Sent by* is still the person whose request started
  it. People, flows and application users never count as SYSTEM.
- **At most once:** a used link is 409 `invite_used`. Every other miss
  (expired, revoked, wrong secret, a route that stopped taking invites) is the
  same 404 `invite_not_found`. Email-bound links need that person signed in
  (401 / 403).

**Queued (1.61.0):** a create or update through a link takes `Prefer: respond-async` on a route with `queuedWrites`: the link is spent at once and the row lands in the background. Feedback invites work this way; see `references/async-writes.md`.

**Signed in, without the link (2.4.0, every scope).** `GET /{scope}/me/invites`
lists the open invites sent to the signed-in person, newest first, at most 50:
sent to their sign-in address, or sent to no address and naming one of their
contacts. A link sent to nobody in particular is never listed: it's a bearer
token an officer may have handed to someone else. Only invites they could use
now (not used, claimed, revoked or expired, batch open, route still taking
them, row still open). Each has `id`, `operation`, `route`, `recordId`,
`record` (the route's lookup fields, e.g. the case number), `child`, `fields`
for an update, a batch step's `title`, `message`, `instructions`, `createdOn`,
`expiresOn` and `batch`; never a link. Answer one on any invite URL above with
**`X-Invite-Id: <id>`** plus the person's `Authorization`, in place of
`X-Invite-Token`: describe, then the one write, spent once as the link would be.
Anyone else, an unknown id, or an id sent beside a token is the same 404
`invite_not_found`; no sign-in is 401 `invite_sign_in_required`. Audited as a
signed-in use with `_allowed.withoutLink: true`. A scope whose own table is
called `invites` keeps `/me/invites` for that table. SDK: `client.me.invites()`
and `client.inviteById(id)` (an ordinary invite client). MCP:
`list_my_invites`. In a portal, this is the "Needs your reply" list on the
resident's home page and a banner on the record; call it a request, not an
invite.

**Instructions (1.59.0, solution 2.10.0.0)** are `instructions` on the invite
(and on a batch and each of its steps): the ask as headed sections,
`[{ "label": "Instructions", "text": "Please upload a valid passport" }, { "label": "More details", "text": "Photo pages a, b and c" }]`.
Up to 10 sections; plain text only (HTML is a 400); a section has `label` and
`text` and nothing else, because it describes the whole ask, never a field
(a `field` key is a 400). With no `message`, the message is written out from
them (`Label: text` lines). Describe returns them as `instructions` beside
`message`, only when the sender gave some. On an invite page, show each label
as a heading with its text below it, **as text** (React's `{text}`, never
`dangerouslySetInnerHTML`; keep the line breaks with `white-space: pre-line`),
and fall back to `message` when there are none. The page sees them before an
email-bound invite's address signs in, like the message. The Dataverse actions
take them as `Instructions`, a JSON list as text.

**Preset values (1.47.0)** are `values` on the invite: fields the sender fixes
and the invitee sees in describe but can't send or change. Sending one anyway
is a 400 before the link is spent. They're re-checked every time the link is
used: one that no longer fits the route makes the link a 404.

| Operation | `values` can name |
|---|---|
| `create` | Writable fields of the new or child row (a note's `subject`) |
| `update` | Writable fields not in `fields` |
| `upload` | Declared document columns (`Title`), and where the file goes: `folder` and `library` (1.48.0), unless the route fixes them; `library` must be one of `documents.upload.libraries` |
| `invoke` | The action's parameters |

Never a lookup, never a column that decides who gets in. A link can't do more
than its sender could themselves.

```jsonc
// "Tell us where it is": a note with a preset title
{ "operation": "create", "target": "casenotes", "values": { "subject": "Where exactly it is" },
  "message": "Can you tell us exactly where the pothole is?" }
// "Send a photo of your Blue Badge": into the Evidence library, a Blue Badge folder, titled
{ "operation": "upload", "values": { "Title": "Blue Badge", "library": "Evidence", "folder": "Blue Badge" } }
// The same from Dataverse (solution 2.8.0.1+): Values is a JSON string
cpa_SendInviteEmail { "Table": "incident", "RecordId": "…", "Operation": "upload",
  "ToContactId": "…", "Values": "{\"Title\":\"Blue Badge\",\"library\":\"Evidence\"}" }
```

### Why there is no delete

The record handler allows `GET` and `PATCH`; the list handler allows `GET` and
`POST`. That is the whole matrix. Citizen-facing deletion of a Dataverse row is
not something the API is willing to do.

Deactivation is a write to `statecode`:

```http
PATCH /api/v2/default/me/case/{id}
{ "statecode": 1 }
```

**`incident` is the exception.** Dataverse rejects a plain `statecode` PATCH on
a case; closing one requires the `CloseIncident` action, which also needs a
resolution record. Do not design a "close my case" button as a `statecode`
update and expect it to work.

A wrong verb comes back as:

```json
{ "error": "Method Not Allowed", "message": "Method not allowed", "statusCode": 405 }
```

**Do not read `Access-Control-Allow-Methods` for the answer.** It is set from
the *handler's* verb list, before the tier or the table is looked at, so a list
route advertises `GET, POST, OPTIONS` even while refusing the `POST` you just
sent. It tells you what the handler implements, not what this route will accept.

Three more 405s are about the *route* rather than the verb. The first is
word-for-word the plain wrong-verb message above, so only the tier you called
tells them apart:

| `message` | Cause |
|---|---|
| `Method not allowed` | `POST` to `team` or `all` — create is `me`-only |
| `Public access is read-only` | `POST` to `public` on a table without `publicCreate` |
| `Lake-backed tables are read-only` | Any write on a route served from the data lake |

## Scope-level routes

| Route | Verb | Auth | Returns |
|---|---|---|---|
| `/{scope}/me/whoami` | `GET` | valid token | identity, contact, companies |
| `/{scope}/me/companies` | `GET` | valid token | `{ companies, hasMultiple }` |
| `/{scope}/me/claimable-companies` | `GET` | valid token | companies the caller could link to |
| `/{scope}/me/register` | `POST` | valid token | self-registration, where the scope enables it |
| `/{scope}/schema[?table=]` | `GET` | **none** | published tables, or one table's fields |
| `/{scope}/openapi.json` | `GET` | none | OpenAPI document for the scope |
| `/{scope}/choices[/{table}[/{field}]]` | `GET` | see below | option sets |
| `/{scope}/negotiate` | `POST` | valid token | SignalR connection details |
| `/{scope}/mcp` | `POST` | token | MCP endpoint |
| `/{scope}/mcp-keys` | `POST` | token | mint an MCP key |

`schema` needs no credentials, which makes it the right readiness probe and the
right way to discover field names before writing a query.

### whoami

```json
{
  "identity": {
    "sub": "…",
    "email": "someone@example.com",
    "permissions": ["case", "case:team", "case:write"]
  },
  "dataverseContact": {
    "contactid": "…",
    "emailaddress1": "…",
    "fullname": "…",
    "accountid": "…",
    "companyName": "…"
  },
  "companies": [
    {
      "companyId": "…", "contactid": "…", "accountId": "…",
      "companyName": "…", "fullname": "…",
      "isDefault": false, "isCurrent": true
    }
  ],
  "hasMultipleCompanies": false
}
```

`dataverseContact` is `null` when no contact matched the email claim, and
`identity.email` is absent when the token carried no email claim at all — the
call still returns 200 in both cases. This is intentional: `whoami` is a
diagnostic and answers wherever it can. See `troubleshooting.md`.

### choices

Three shapes, depending on how specific you are:

```jsonc
// /{scope}/choices
{ "tables": [ { "table": "case", "fields": { "statuscode": [ … ] } } ] }

// /{scope}/choices/{table}
{ "table": "case", "fields": { "statuscode": [ { "value": 1, "label": "In Progress" } ] } }

// /{scope}/choices/{table}/{field}
{ "table": "case", "field": "statuscode", "choices": [ { "value": 1, "label": "In Progress" } ] }
```

Most routes publish their choices openly, so no permission is needed. A route
that does not requires *any* permission on the subject, and otherwise answers
`403 No permissions for table '<route>'. Requires any permission for this
table.`

Asking for a non-choice field is a 404 that says so, naming the field's actual
type — useful when you are not sure whether something is a choice or a lookup.

## Tier availability is per route

A route only serves `me` if it declares a contact join path, and only serves
`team` if it declares a team join path. Ask for a tier it does not support and
you get a **404**, not a 403:

```
Table "servicecatalogue" does not support /me access. Use /all/servicecatalogue instead.
```

The message names the tier that will work. This is a configuration fact about
the route, not anything to do with your permissions — no grant will change it.

## Admin routes

Note the segment order — `_admin` comes **before** the scope, unlike everything
else:

| Route | Verbs | Auth |
|---|---|---|
| `/api/v2/_admin/scopes` | `GET` | **none** — public. Returns `{ scopes, scopeAuth }` |
| `/api/v2/_admin/{scope}/table-manager/defaults` | `GET`, `PUT` | `admin:{scope}` |
| `/api/v2/_admin/{scope}/table-manager/{table}` | `GET`, `PUT`, `DELETE` | `admin:{scope}` |
| `/api/v2/_admin/{scope}/table-manager/{publish\|unpublish\|remove\|drafts\|recycled\|validate\|reset}` | mixed | `admin:{scope}` |
| `/api/v2/_admin/{scope}/table-definitions` | `GET` | admin credential |
| `/api/v2/_admin/{scope}/discover` | `GET` | admin credential |
| `/api/v2/_admin/{scope}/custom-api-*` | mixed | `admin:{scope}` |

`table-manager/defaults` returns `{ "scope": …, "defaults": …, "effective": … }`
— `defaults` is the stored blob, `effective` is the filesystem baseline merged
with it. **When they disagree, `effective` is what the API will apply.**

Admin credentials are covered in `admin.md`.

## API versions (API 2.6+)

When a response's shape has to change, the client says which API version it was
written for, as a parameter on `Accept`, and gets that version's shapes:

```http
Accept: application/json; api-version=2.6
```

- `/api/v2/` is the generation; `api-version` is the release within it, as in the
  release tags and notes.
- **No `api-version`:** the deployment's `DEFAULT_API_VERSION` (or
  `{SCOPE}__DEFAULT_API_VERSION`). Unset, it's 2.1, the shapes before versioning,
  and upgrading the API never moves it. So a portal calling with `fetch` keeps
  working; raise the default only once its code reads the new shapes.
- **The SDK sends its own** (`API_VERSION`, SDK 2.6+) and reads the old shapes too,
  so it works against an older API (an API before 2.6 ignores the parameter).
- `major` or `major.minor` only: anything else is `400` with
  `code: "invalid_api_version"`. A version newer than the API knows gets its newest shapes.
- An old shape carries `Deprecation: true` and
  `Link: </api/v2/{scope}/openapi.json>; rel="deprecation"`, both readable from a
  browser. Versioned responses carry `Vary: Accept`.
- On `Accept`, not a header of its own, so no CORS preflight, and gateways pass it.

| Since | What changes |
|---|---|
| 2.6 | `GET …/{id}/files` answers `{ data }`, as every other list does, instead of `{ value }` |

## Response headers

| Header | Meaning |
|---|---|
| `x-correlation-id` | On **every** response. Capture it — it is what support needs to find your request in the logs |
| `X-Cache: HIT` / `MISS` | Present **only when the response cache is enabled**, which it is not by default. A `HIT` explains a stale read |
| `X-Data-Source: lake` | The read was served from the data lake rather than live Dataverse. Lake rows carry no `_label` enrichment and are read-only |
| `X-Deprecated-Field` | Format `old=>new`, comma-separated (e.g. `_objectid_value=>incidentid`). Not an error today; fix it before it becomes one |

The first three are listed in `Access-Control-Expose-Headers`, so a browser
client can actually read them.

## Operational endpoints

`/health` and `/cache-stats` exist **only on the container deployment**. They
are not in the serverless route table at all, so a monitor pointed at `/health`
will report a perfectly healthy Vercel deployment as down.

Use `GET /api/v2/{scope}/schema` as the universal readiness probe: it needs no
credentials, exists on every deployment, and a 200 additionally proves the
scope's configuration loaded — which a generic health check would not tell you.
