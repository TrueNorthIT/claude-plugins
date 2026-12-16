# Modelling patterns

How to decide what a route's Terraform should say. Every pattern here is drawn
from a live portal running on the Contact API.

## Row scoping is the whole job

The API never trusts a caller to filter their own rows. Each route declares how
its rows join back to the signed-in person, and the API rewrites every query
accordingly:

| Tier | Meaning | Declared by |
|---|---|---|
| `me` | Rows belonging to the caller's own contact | `contact_join_step` |
| `team` | Rows belonging to anyone at the caller's account | `team_join_step` |
| `all` | Every row in the table | neither — it opts out of scoping |

Getting the join right is what makes `["me"]` safe. Reaching for `["all"]`
because a join was hard is how a portal leaks another customer's data.

### The trivial joins

A contact route joins to itself; an account route joins through its primary
contact:

```hcl
# on the contact route — "me" is the row itself
contact_join_step {
  table = "contacts"
  from  = "contactid"
  key   = "contactid"
}

# on the contact route — "team" is everyone under the same account
team_join_step {
  table = "accounts"
  from  = "parentcustomerid_account"
  key   = "accountid"
}
```

### Multi-hop joins

Steps are ordered; each walks from the current table to the next. A case owned
by a contact is one hop (`customerid` → `contacts`). A project task owned via
its project is two.

### Ownerless children need a reverse join

Some tables have no per-person owner at all — a venue slot, an order line, an
uploaded file. There is no contact column to scope by, so the child is hung off
an **owned parent** and the parent governs it.

On the child route, the first step walks the parent's collection-valued
navigation property **backwards** (`reverse = true`), then continues forward to
the contact. The API compiles this to an OData `any()` lambda:

```hcl
# booking ← servicebooking → contact
contact_join_step {
  table   = "tn_citizenservicebookings"
  from    = "tn_booking_csb"   # collection nav (relationship schema name)
  key     = ""
  reverse = true
}
contact_join_step {
  table = "contacts"
  from  = "tn_Citizen"
  key   = "contactid"
}
```

Do **not** give an ownerless child `["all", "write:all"]` to work around its
missing owner. The reverse join lets it stay `["me", "write"]`.

Then prove it filters. A route that returns the whole table looks exactly like
one that is scoped, right up until somebody else's rows turn up:

```bash
contact-admin tables test-query <route> --tier me --contact-id 3f2a8c1e-0000-4000-8000-000000000000
```

A contact id that matches nobody must get nothing back. Rows mean the route is
returning the table, not the caller's slice of it — fix that before granting it
to anyone.

### Files and email: reach the file through its row

A note's attachment and an email's attachments are files. Declare `files` on
the route and the API serves them as 5-minute download links, never inline
(provider v1.5.0+, API 1.31.0+). A note is its own file:

```hcl
files = { content = "documentbody", file_name = "filename", mime_type = "mimetype", size = "filesize" }
```

The content column then drops out of `fields`. Without `files`, a declared
`documentbody` (or `body` on `activitymimeattachments`) returns the whole file
inline to anyone who can read the row: the exporter flags it with `# CHECK:`.

Email attachments are rows of a **child** table. Don't publish
`activitymimeattachments` as a route of its own. Dataverse can't filter an
attachment by its email's parties, so it has no join path that holds. Hang the
files off the email route instead, and the API reaches each file through an
email the caller can already see:

```hcl
# emails the contact was on — sender, to, cc or bcc — never "regarding"
contact_join_step {
  table   = "activityparties"
  from    = "email_activity_parties"
  key     = "activitypartyid"
  reverse = true
  match   = { participationtypemask = [1, 2, 3, 4] }
}
contact_join_step {
  table = "contacts"
  from  = "partyid_contact"
  key   = "contactid"
}
filters = ["statecode eq 1"] # sent or received; drafts are statecode 0

files = {
  table         = "activitymimeattachments"
  primary_key   = "activitymimeattachmentid"
  parent_column = "objectid"
  content       = "body"
  file_name     = "filename"
  mime_type     = "mimetype"
  size          = "filesize"
}
```

Two reasons it's the activity parties and not `regardingobjectid`:

- Staff file internal email *Regarding* a contact or their case. A Regarding
  join shows the customer all of it.
- `match` is what stops the party join doing the same thing. Dataverse adds a
  Regarding party (mask 8) for whatever the email is filed against, so a party
  join without `match` would still count the contact as on the email.

Grant it `["me"]` only. Prove it with `test-query` as above, and on a real email
that is filed against the contact without them on it.

### Creating an ownerless child

The parent carries a `create_default` binding the caller, plus an `expand` for
the lookup that points at the child:

```hcl
create_default {
  field      = "tn_Citizen"
  bind_to    = "contact"
  entity_set = "contacts"
}

expand {
  lookup_field  = "tn_Booking"
  related_table = "bookableresourcebooking"
  field { name = "starttime", type = "datetime", description = "Slot start" }
}
```

The citizen then `POST`s the parent with the child nested inside it. The API
authorises against the **parent's** `create` permission, so the child needs no
`create` permission and no join path of its own for that write.

Read that the other way round too: an `expand` from a parent into a child lets
anyone who can create the parent create that child, whatever the child route
is granted. Only expand into children citizens may create. The nested body is
validated against the **child** route's `fields`, so that is where to restrict
it: writable only what a citizen may set at creation (a booking's start time,
the resource they picked), `read_only` for everything else. A lookup the child
genuinely needs stays writable — `read_only` would drop it on create too — so
give it a `lookup_table`.

Generic shape: **Order → OrderLine**. The order is customer-owned; the line is
not.

## Permissions

`default_permissions` is the baseline every caller gets; per-user grants in
`cpa_apipermission` are unioned on top at request time. "Every caller" means
every token the scope accepts:

- **callers with no Dataverse contact** — refused at `me` and `team`, which need
  one, but not at `all`, which doesn't;
- **users of every other portal on the deployment**, unless this scope sets its
  own OIDC audience — one token works across all scopes that share one;
- **anyone at all**, where the identity provider allows self-service sign-up.

So `all`, and every action ending in `:all` — `write:all`, `lookup:all`,
`invoke:all` — never go in `default_permissions`. `case = ["all"]` there hands
every case to anyone who can create an account, and `invoke:all` lets them run
a custom API on any record that exists. Unscoped access belongs to named staff,
as per-person grants.

Defaults are keyed by route name, so they apply the moment a route by that name
is published — including a route added to an existing scope whose defaults
already mention it. (A key that names a `permission_group` but no route grants
nothing.)

```hcl
default_permissions = {
  contact = ["me", "write"]                     # edit your own profile
  account = ["me", "team"]                      # read-only
  case    = ["me", "team", "write", "create"]   # raise and update your own
}
```

Read tiers are `me` / `team` / `all`; each of `write`, `create`, `lookup` and
`invoke` has plain, `:team` and `:all` variants. An unrecognised action is
rejected when the defaults are published — the apply fails with a 400 naming
it, rather than publishing a broken scope. (A typo in a per-person
`cpa_apipermission` string is not caught at all: it silently grants nothing.)

**`team` is only as narrow as the account model.** It means every row reachable
from the caller's account. In a business portal that is their colleagues; in a
citizen portal whose contacts were bulk-loaded under one catch-all account, it
is every citizen. Check how contacts are parented before granting `team`.

**A grant never promotes itself to a higher tier.** Permission strings parse as
`<subject>[:<operation>][:<tier>]`, so a bare `case:write` is tier `me`. The
implication engine matches on subject and only ever lets read imply lookup —
write and create imply nothing. So holding `case:write` can never produce
`case:write:team`, and `PATCH /team/case/{id}` returns `403` from the server
whatever the frontend does.

That asymmetry is usually the point rather than a limitation, and it is worth a
comment in the config wherever it is load-bearing. **Read your colleagues'
records, edit only your own** is expressed entirely by granting `write` and
withholding `write:team`. It is not a UI decision, and a portal that enforces
it in React alone has not enforced it.

### Sharing a permission between routes

Notes attached to cases shouldn't need their own permission. Give the child
route a `permission_group` and leave it out of `default_permissions`:

```hcl
resource "dataversecontact_table" "casenotes" {
  route_name       = "casenotes"
  required_permission = "casenotes"
  permission_group = "case"   # inherits whatever `case` was granted
  # …
}
```

"Whatever `case` was granted" includes every per-person grant on the `case`
subject, `case:all` and `case:write:team` among them. Put a child in a group
only if everyone who may see the parent may see the child — staff-only notes do
not qualify.

### The public tier

`public_read` puts a route on the unauthenticated tier — right for a knowledge
base or a service catalogue, and it needs no entry in `default_permissions` at
all. `public_create` allows unauthenticated POST, which is how an anonymous
"report it" form works. Both default to `false`; turn them on deliberately, and
know what each hands out:

- **`public_read`** — every column in `fields`, not just `default_select` (a
  caller can `select` and `filter` on any of them), every configured `expand`,
  and every row the route's `filters` allow, by paging. Put only columns in
  `fields` that you would print on a public web page.
- **`public_create`** — anonymous inserts. With no caller, `create_default`
  binds nothing and lookups aren't checked against anyone's rows, so the
  anonymous caller sets every writable field. Give the route no writable lookups
  and no writable join-path columns — otherwise anyone can attach a record to a
  contact of their choosing — and a short `default_select`, because the 201
  echoes the row. It doesn't need `public_read`.
- **Neither has rate limiting.** The API does none of its own. A public route
  needs rate limiting or a WAF at the edge; a CAPTCHA in the portal protects
  nothing, because the endpoint can be called without the portal.

## Custom APIs: scope the record, not the call

A custom API runs as the API's service principal, so its definition is the
only thing between a citizen and whatever it does. Model it like a route: say
which tiers it answers on, and whose record each tier may name. The full schema
and the publish rules are in `provider-reference.md`; the decisions are these.

**Pick the shape from what the API takes.**

| The Dataverse API… | Shape | Definition |
|---|---|---|
| is bound to a table | bound | `target = { table = <the route on that table> }` |
| takes the record as a parameter | unbound on a record | `target = { table = …, recordIdPath = "<param>" }` |
| takes the record's reference number (a `string` such as a ticket number) | unbound on a record, named by key | `target = { table = …, recordIdPath = "<param>", recordKey = "<column>" }` — needs an alternate key on the column |
| takes no record — it acts for the caller | caller-scoped | `callerParameters = { "<param>": "contactId" }` |
| returns data anyone may see, changes nothing | public | `tiers = ["public"]`, no target |

Don't write `isFunction`, `bindingType` or the bound table: publishing reads
them from Dataverse's `customapis` table, and refuses a definition that states
them differently. Only a built-in message (`CloseIncident`, `ExpandCalendar`) or
a classic process action, which aren't in `customapis`, declares them.

**Point `target.table` at the route that already scopes that record.** The
check then reuses that route's join — multi-hop, reverse, company model — so
the API can't drift from what the citizen can read:

```json
{
  "routeName": "reschedule-booking",
  "dataverseUniqueName": "tn_RescheduleBooking",
  "tiers": ["me"],
  "target": { "table": "servicebooking", "recordIdPath": "ServiceBookingId" },
  "callerParameters": { "CitizenId": "contactId" },
  "requestParameters": [
    { "uniqueName": "ServiceBookingId", "displayName": "Booking", "type": "guid" },
    { "uniqueName": "NewSlotStart", "displayName": "New slot", "type": "datetime" },
    { "uniqueName": "CitizenId", "displayName": "Citizen", "type": "guid" }
  ]
}
```

```hcl
resource "dataversecontact_custom_api" "reschedule_booking" {
  scope       = var.scope
  route_name  = "reschedule-booking"
  schema_json = file("${path.module}/schemas/RescheduleBooking.customapi.json")
  depends_on  = [dataversecontact_table.servicebooking]
}
```

and in `default_permissions`, keyed by the API's route name:
`"reschedule-booking" = ["invoke"]`. Each tier in `tiers` needs its grant —
`invoke` opens `me`, `invoke:team` opens `team` — and, as for tables, never
`invoke:all` in defaults.

**List only the tiers the portal calls.** `me` for a citizen's own records,
`team` where colleagues act on each other's. A tier listed is a URL that
answers.

**Every record-shaped parameter is the target's, the caller's, or a decision.**
Publishing refuses a `guid` / `entityReference` / `entity` parameter the server
doesn't fill. Mark one `"unchecked": true` only when any record genuinely is
acceptable there — a reference-data id, say — and say so in review.

**A parameter the citizen mustn't choose is fixed, not defaulted.** When the
Dataverse API declares an input the portal should never set — `IsPrivate` on a
case note, a source or channel code, a staff-only status — put it in
`fixedParameters` (`{ "IsPrivate": false }`, API 1.30.0+). The server then
sends that value whatever the client posts. A `default` on the parameter only
fills it when the client sends nothing, so a citizen can still send `true`;
use `default` for convenience, never as a control. Keep the parameter in
`requestParameters` either way.

**Caller-scoped means the plugin filters.** `callerParameters` guarantees the
id is the caller's; it doesn't stop the plugin returning someone else's rows.
Read the plugin before granting it.

**Legacy definitions** — `ownershipCheck`, no `tiers` — still publish. When you
adopt one, convert it: `ownershipCheck` becomes `target`, add `tiers`, and
change the portal to put the record in the URL.

**Check the deployment first.** `tiers` needs API 1.26.0 or later on every
deployment that serves the scope; an older one reads a tiered definition as a
legacy one with no ownership check. See *Rollout* in `provider-reference.md`.

## Self-service sign-up

Three settings on `permissions_sync` decide whether a stranger who signs in can
become a customer:

```hcl
allow_self_register = true

company_model = { strategy = "parent-account" }

join = {
  strategy      = "domain-list"
  domain_field  = "new_portaldomains"
  require_match = true
}
```

- `allow_self_register` — a signed-in caller with no Dataverse contact can
  provision one via `POST /me/register`, with the email from their token, and
  holds `default_permissions` from that moment. Anyone who can create an
  account at the identity provider can do this.
- `company_model` — how a person resolves to the companies they may act as.
  `parent-account` is the classic model (one contact per company).
  `associated-accounts` is for one contact linked to several companies, and
  needs `associated_accounts = { relationship = "…" }` or a `fetch_xml`.
- `join` — how a new user is matched to a company. `domain-list` compares their
  email domain, exactly, against a column on each account. With
  `require_match = true`, a domain on no company is refused sign-up entirely;
  with `false` they get an unlinked contact for staff to link later — fine only
  if an unlinked contact holding just the defaults can't reach anything it
  shouldn't.

The `domain_field` column is now an access-control list: whoever can edit it
decides who may join that company. Keep it staff-maintained and `read_only` (or
absent) on every route, including the account route. Never put a shared or
consumer domain in it. The API refuses a short built-in list (gmail.com,
outlook.com, icloud.com and the like), but treats anything else — an ISP's
domain, a regional mail provider's — as a company's own.

The email the domain comes from is the token's email claim, which the API takes
on trust. The identity provider must only issue verified addresses there; Entra
External ID's email sign-up does.

**Which contact column people sign in with.** The API matches the token's email
to `contact.emailaddress1`, or to the deployment's `CONTACT_EMAIL_COLUMN` if the
API sets one. If this customer keeps the portal address in another column, set
`contact_email_column = "emailaddress2"` (provider v1.2.0+), which wins over the
deployment's default: sign-in, `POST /me/register` and `create_contact` all use
that column instead, and the API refuses any update that would change it. Keep
it `read_only` on every route anyway. Fill it on existing contacts before
switching — switching changes which contact each person signs in as, and anyone
whose address isn't there yet stops being recognised.

**Only some contacts may sign in.** If the customer's Dataverse holds contacts
who must not get portal access, set `contact_filters` (provider v1.4.0+) to the
conditions a contact must meet, e.g. `contact_filters = ["cpa_portaluser eq true"]`.
A contact with the email that fails them gets a `403` with
`code: "contact_not_enabled"` ("not set up for online access") on every call,
and `POST /me/register` won't create a second contact to get round it. A
self-registered contact won't meet them unless something sets the column, so
pair them with officer provisioning, or a flow that switches the contact on.
Keep every column the filters read `read_only` on every route: a caller who can
write it can switch themselves on.

## Portal events: writing to Dataverse when people sign in

Some things happen to a person that only the API sees, so Dataverse never hears
of them: a first sign-in, a return visit, a self-registration, joining a company,
being turned away. `events_json` on `permissions_sync` (provider 1.14.0+,
Contact API 1.64.0+) says what the API writes when they do. It's configuration:
no code, no flow. Writes **through** the API (a case created, a contact updated)
aren't events: Dataverse already sees them, so a flow or plugin on that table is
the answer there.

| Event | Fires |
|---|---|
| `firstSignIn` | A contact's first signed-in request, while the contact's date column (`since`, else the first `setColumns` column set to `"{now}"`) is empty |
| `visit` | A request when the last visit is more than `atMostEvery` old (default `"8h"`). The API never sees a sign-in, only requests, so "visit" is the honest name |
| `registered` | `POST /me/register` made the contact |
| `joinedCompany` | `register` made the contact under a company (domain join) |
| `signInRefused` | A deactivated or not-enabled contact was turned away (`{reason}` says which), at most once per `atMostEvery` (default `"1h"`) |

Patterns that come up:

- **"Show on the contact that they're a portal user."** `firstSignIn` with
  `setColumns = { new_portaluser = true, new_portalfirstsignin = "{now}" }`.
  The date column is what tells the API it already fired. Turned on for a live
  portal, everyone gets stamped on their next visit.
- **"When did they last use it?"** `visit` with
  `setColumns = { new_portallastvisit = "{now}" }`.
- **"Store their External ID."** `visit` with an `upsertRow` on a table of
  the customer's: `key = ["new_externalid", "new_contact"]`, `columns` with
  `"{externalId}"`, `"{issuer}"`, `"{contact}"`, `"{now}"`, and
  `onCreate = { new_firstseen = "{now}" }`. With one contact per company
  (`parent-account`), keep `new_contact` in the key so each company contact
  gets its row; with `associated-accounts` the External ID alone will do.
  `{externalId}` is the token's `oid` (the same in every app in the tenant),
  else `sub` (Auth0, B2C): never key on Entra's `sub`, which differs per app.
  An MCP API key minted from Contact API 1.64.0 on carries the sign-in it was
  minted from, so an agent is recorded as the same person; an older key gives
  its own subject with issuer `mcp-key`, so key `new_issuer` too. No
  alternate key is needed.
- **"Point a lookup at reference data"** (which system an identifier came
  from, a type, a category). Name the row by its alternate key, never its GUID:
  `new_issuingsystem = { key = { new_name = "Entra External ID" } }` (Contact
  API 2.11.0+). The GUID is different in every environment; the key isn't, so
  one config serves dev, test and prod with no per-environment variable. The
  key names columns of the table the lookup points at, which needs an **Active
  alternate key on exactly those columns** in the customer's solution (the
  only way Dataverse keeps the name unique). Values are literals (text, or a
  number for a number or choice column). It works in `setColumns`, `columns`,
  `onCreate` and as an `upsertRow` key column. Not for a lookup to several
  tables (customer, regarding).
- **"Log every sign-in" / "log refused sign-ins."** `createRow` on a log table.
  On a gated event, give it a date column on the contact too (a `setColumns`
  column set to `"{now}"`), or each server remembers on its own and the odd
  duplicate row is written: the apply warns about it.
- **"Write a row to a table when they sign in."** Decide first whether that's
  once per person (`firstSignIn`) or each time they come back (`visit`, at most
  once per `atMostEvery`). Both together, with a date column on the contact so
  every server agrees it has fired:

  ```hcl
  resource "dataversecontact_permissions_sync" "scope" {
    # … scope, defaults, invite_url …
    events_json = jsonencode({
      firstSignIn = {
        setColumns = { new_portalfirstsignin = "{now}" }   # the date column: fires once per contact
        createRow  = { table = "new_portalsignin",
                       columns = { new_contact = "{contact}", new_kind = "First sign-in",
                                   new_signedinon = "{now}", new_channel = "{channel}" } }
      }
      visit = {
        atMostEvery = "8h"
        setColumns  = { new_portallastvisit = "{now}" }
        createRow   = { table = "new_portalsignin",
                        columns = { new_contact = "{contact}", new_kind = "Visit",
                                    new_signedinon = "{now}", new_channel = "{channel}" } }
      }
    })
  }
  ```

  `table` is the table's logical name and the columns' too; `"{contact}"` fills a
  lookup to contact, `"{now}"` a date, a choice takes its number or label. The
  table (`new_portalsignin` here) and its columns must already exist in the
  customer's solution, and the API's application user needs create on it.
  Want one row per person that updates instead of a growing log? Use
  `upsertRow` with `key = ["new_contact"]`.
- **"Tell the account manager when someone joins their company."** Not an
  event action: write a row (`joinedCompany` → `createRow`) and let a Power
  Automate flow on that table send the email. Events hold no logic.

What to check before you write it:

1. **The tables and columns exist in the customer's Dataverse**, in their own
   solution. The API never creates them. Discover them as in step B2; if one is
   missing, say what to add rather than inventing a name. Saving fails on a
   missing table or column, a column that can't be set, or a value of the wrong
   type (`"{now}"` only into a date, `"{contact}"` only into a lookup that points
   at contact, a choice by its number or label).
2. **The API's application user can write there**: update on the contact
   columns, create, read and update on the tables, Append on a table holding a
   lookup, and Append To (plus Read, for a row named by key) on the table it
   points at. A missing privilege doesn't
   fail the apply; it shows as `PortalEventFailed` in the deployment's App
   Insights.
3. **Nothing decides who signs in.** The API refuses, on save, any event that
   writes the sign-in column, a `contact_filters` column, `parentcustomerid`,
   `join.domain_field`, or rows in contact, account or a `cpa_` table. So an
   event can't switch someone on for `contact_filters`: that stays an officer's
   decision, or a flow's.
4. **A lookup named by key** needs its alternate key Active and the row
   present in **each** environment the config is applied to. The apply fails
   with `events_invalid` naming the column when either is missing (no key,
   still building, failed to build, or no such row): add the key or row to the
   customer's solution, don't fall back to a GUID. A fixed GUID that names no
   row only warns on the apply, which is how a GUID copied from another
   environment shows up.
5. **The rows are personal data** in the customer's tables when they carry
   `"{email}"` or `"{externalId}"`. Say so in the handover, with who can read
   the table.

Every event write is in the audit (tier `event`, route `event:<name>`), runs
after the response (it never slows or fails a sign-in), and a scope with no
`events_json` makes no extra request.

## SharePoint documents: the record's files, as a table

Treat a record's SharePoint folder as **a child table of the record**. It has
its own permission subject, fields (`library`, `folder` and the rest), declared
columns, fixed filters, and fixed values on create (upload). Decide it the way
you'd decide a child route:

- **Who lists?** Grant the documents' subject (`casedocuments = ["me"]`), never
  just the case. Add a fixed filter such as `ShowOnPortal eq true`, so an
  officer chooses what a citizen sees.
- **Who adds?** `create` lets signed-in citizens upload whenever they like. A
  scope where a resident only sends a file **when asked** grants no `create`,
  and uses `upload { invites = true }` instead (see invites below).
- **What's fixed on every upload?** Put it in `upload.columns`, so the citizen
  can see their own file (`ShowOnPortal = "true"`) and it's marked as theirs
  (`Source = "Resident"`). From Contact API 1.48.0 the same map fixes **where**
  it goes: `folder = "Evidence"` (inside each case's folder) and
  `library = "Proof"`. These are fields like the others, not special settings.
- **Several libraries?** Only for invites: `upload.libraries = ["Evidence"]`
  lists the libraries an upload invite may pick. Every library a file can land
  in needs the declared columns, or uploads there fail (503).
- **Invites to a library customers' own uploads mustn't use** (a staff-only
  Private library beside a Shared one): a second, invite-only route. See
  *Different rules for invites: a second route* below.

## Invite links: one thing, once, with no account

An invite is a link a council sends so someone with no account can do **one**
thing **once**: add a note to their case, change named fields, upload one
document, or run one action. Turn it on per route (`invites = ["create"]` on
`casenotes`, `["update"]` on `case`, `upload { invites = true }` for documents)
and set `invite_url` on the permissions sync.

- **Who sends?** Usually officers, from Dataverse (`cpa_SendInviteEmail` in a
  button or a flow, role *Portal Invite Sender*). Then the citizen scope grants
  **no** `invite` permission. Grant `<subject>:invite` only if portal users
  themselves should send links, and only with the matching do-it-yourself
  permission.
- **Preset values** fix what the invitee makes, per invite: a note's
  `subject`, a document's `Title`, and from 1.48.0 its `library` and `folder`.
  The invitee sees them and can't change them. A route's fixed upload columns
  win: an invite can't preset what the route fixes.
- **A link never does more than its sender could.** Lookups and access-deciding
  columns are never offered or preset, and a closed case (filtered out of its
  route) takes no notes.

### Different rules for invites: a second route

A route's rules (its writable fields, write rules and upload libraries) apply
to signed-in callers and to invites alike. When the brief says officers can ask
for something customers can't do for themselves, put the invite on **a second
route over the same table** that only invites can reach. Typical briefs:

- "Officers collect sensitive evidence into the case's Private library, but
  customers' own uploads go to Shared."
- "An officer can ask the customer to correct a field the portal doesn't let
  them edit."

```hcl
# Invites only. Deliberately NOT in default_permissions: adding caseprivate or
# caseprivatedocuments there would show every customer the Private documents.
resource "dataversecontact_table" "caseprivate" {
  scope                  = var.scope
  route_name             = "caseprivate"
  dataverse_table        = "incidents"
  dataverse_logical_name = "incident"
  primary_key            = "incidentid"
  required_permission    = "caseprivate"
  # the same row scoping as the main case route
  contact_join_step { table = "contacts", from = "customerid_contact", key = "contactid" }
  fields = { incidentid = { type = "string", read_only = true } }

  documents {
    permission = "caseprivatedocuments"
    columns    = { Title = "string" }
    filters    = ["library contains '-Private-'"]
    upload {
      invites = true
      allowed = { library = ["*-Private-*"] }
    }
  }
}
```

The main `case` route keeps `allowed = { library = ["*-Shared-*"] }`, so
signed-in uploads still go to Shared.

- **No grant, ever.** Leave the route and its documents subject out of
  `default_permissions`, and don't give it a `permission_group` (that would
  inherit everything the main route is granted). The invite link is its only
  way in: one action, on one record, once. Put the warning in a comment beside
  the resource, as above.
- **Same row scoping as the main route**, and only the fields the invite
  needs.
- **Officers send on it by name.** The Dataverse actions pick a table's route
  for themselves only when exactly one route takes that kind of invite. If both
  routes take upload invites, the action refuses with "pass Scope or Route", so
  the officer's button or flow passes `Route = "caseprivate"`. If customers
  never need an upload invite to Shared, turn invites off on the main route
  and nobody has to pass `Route`.
- **Every library the invite route uploads to needs its declared columns**,
  or the upload fails with a 503 (check 13 below).
- Add the new resource to the permissions sync's `depends_on` / `triggers`,
  like any other route.

Don't reach for a second route when one route's rules already fit both
callers: it adds a route to `/schema` and the Table Manager for nothing.

## Async feedback: queued writes and feedback invites

"Make the feedback async" means the resident gets "Sent" at once and the row
lands in Dataverse a second or two later. On the route it's one attribute,
`queued_writes` (provider ≥ 1.13, Contact API ≥ 1.60.0). It only takes effect
when the client also asks (`{ queued: true }` / `Prefer: respond-async`) and the
deployment has a write queue (`WRITE_QUEUE`), so adding it never changes a
portal that doesn't ask. The API behaviour, client code and deployment settings
are in the `contact-api-reference` skill, `references/async-writes.md`.

FCC's case feedback (`fcc-portal-terraform/main.tf`), a rating activity
regarding the case:

```hcl
resource "dataversecontact_table" "casefeedback" {
  scope                  = var.scope
  route_name             = "casefeedback"
  dataverse_table        = "fcc_residentfeedbacks"
  dataverse_logical_name = "fcc_residentfeedback"
  primary_key            = "activityid"
  required_permission    = "casefeedback"

  # A completed activity would vanish under the default "statecode eq 0".
  filters = ["statecode ne 2"]

  contact_join_step {
    table = "contacts"
    from  = "fcc_Contact_fcc_ResidentFeedback"   # on an activity, a custom lookup's navigation property carries the table name
    key   = "contactid"
  }
  parent_table {
    table               = "case"
    navigation_property = "regardingobjectid_incident_fcc_residentfeedback"
  }
  create_default {
    field      = "fcc_contact"
    bind_to    = "contact"
    entity_set = "contacts"
  }

  queued_writes = ["create"]   # answered 202 at once when the client asks
  invites       = ["create"]   # officers can ask for feedback with a link

  fields = {
    activityid  = { type = "string", read_only = true }
    fcc_rating  = { type = "number", required = true, min = 1, max = 5 }
    description = { type = "string", max_length = 2000 }
    fcc_case    = { type = "lookup", lookup_table = "case", value_field = "regardingobjectid",
                    bind_field = "regardingobjectid_incident_fcc_residentfeedback" }
    fcc_contact = { type = "lookup", lookup_table = "contact", bind_field = "fcc_Contact_fcc_ResidentFeedback", read_only = true }
    subject     = { type = "string", read_only = true }
    createdon   = { type = "datetime", read_only = true }
  }
}
```

On the permissions sync: `casefeedback = ["me", "create"]` (no `write`; no
`invite`, since officers send the links from Dataverse), `invite_url`, and the
route in `triggers.tables_hash` and `depends_on`.

- **Write rules still apply to a queued write.** They're checked before the 202,
  so `required` and `min`/`max` give a synchronous 400. Put the rules on the
  route, not in the portal.
- **Queue creates, think before queueing updates.** Queued updates to one row may
  land out of order: `queued_writes = ["create", "update"]` only where the last
  write doesn't depend on order.
- **An invite create isn't bound to the resident.** `create_default` doesn't
  bind on a child created through an invite, so without a Dataverse plugin that
  fills the contact from the parent, invite feedback won't show in the
  resident's `me` list.
- **Averages without exposing comments:** a second, read-only route over the same
  table at the `all` tier publishing only the rating and a grouping column
  (FCC's `servicerating`: `filters = ["statecode ne 2", "fcc_service ne null"]`,
  `servicerating = ["all"]`), read with `/all/aggregate/servicerating`.

## Write rules: decide what a caller may write

`read_only` says a caller can't write a field. Write rules (provider v1.12.0+,
Contact API 1.58.0+) say **what** they may write when they can, and let the
API set a value itself. Reach for them when the brief says any of these:

| The brief says | Write |
|---|---|
| "Every case from the portal is a Web case" | `caseorigincode = { …, fixed = "3" }` |
| "Mark notes sent from the portal" | `subject = { …, fixed = "Sent from the portal" }` |
| "Citizens can raise a question or a problem, not a request" | `casetypecode = { …, allowed = ["1", "2"] }` |
| "Default it to Question" | add `default = "1"` |
| "A case must have a title, under 200 characters" | `title = { …, required = true, max_length = 200 }` |
| "Categories starting Comp, or Enquiry" | `category = { …, allowed = ["Comp*", "Enquiry"] }` |
| "Uploads go to the customer-visible library" | `upload { allowed = { library = ["*-Shared-*"] } }` |

- **The server enforces them, so the portal doesn't have to be trusted.** A
  dropdown that hides an option, or a form that pre-fills a value, is only UX;
  without the rule anyone with `curl` can send the other value. If the brief
  says a value must hold, it's a write rule, not portal code.
- **Choice values, not labels.** Discover them first (`GET /{scope}/choices/{route}`)
  and write the value as a string: `fixed = "3"`.
- **Stay per field.** "Required when the status is Closed", "a postcode in our
  area" or anything that reads another row is a Dataverse plugin or business
  rule, not a write rule. Say so rather than approximating it.
- **`fixed` on update:** the API never rewrites a fixed value on PATCH, so an
  officer's change in Dynamics stays. A caller sending the same value is fine;
  any other value is refused.
- **Uploads with per-service libraries:** pair the listing filter and the
  upload rule, and don't create folders the listing would hide:

```hcl
documents {
  permission = "casedocuments"
  columns    = { ShowOnPortal = "boolean" }
  filters    = ["ShowOnPortal eq true", "library contains '-Shared-'"]
  upload {
    columns = { ShowOnPortal = "true" }
    invites = true
    allowed = { library = ["*-Shared-*"] }
  }
}
```

  With one library there's nothing to set; uploads go to the record's folder
  as before. To pin one library and still have folders made on demand, use one
  exact name: `allowed = { library = ["Case-Docs"] }`.

## Field-level gotchas

**Polymorphic navigation properties are not fields.** `customerid` on a case
and `parentcustomerid_account` on a contact are navigation properties, not
scalar columns. Use them in `team_join_step` and `expand`, but do **not**
declare them in `fields` — the API drops them, and the provider then reports a
state-consistency error on apply.

**`read_only` is the default posture.** Anything a citizen shouldn't PATCH —
identifiers, status codes, `createdon`, computed names — gets
`read_only = true`. Only genuinely editable columns stay writable. The API drops
a read-only column silently, from create as well as PATCH, so there is no
"settable on create only" (a value the **API** sets, never the caller, is
`fixed`: see *Write rules* above); for anything that decides status or ownership,
choose read-only.

**Identity and ownership columns are never writable.** These decide who a caller
*is* and whose a row is, so a writable one is a way to change either:

| Column | Writable, it lets the caller… |
|---|---|
| a column the scope's `contact_filters` read, on any route | switch themselves on: set `cpa_portaluser` (or whatever the filter checks) on their own contact and sign in. With `write:team` or above, switch a colleague on |
| the sign-in column on the contact route (`emailaddress1`, or the scope's `contact_email_column`) | move the key the API matches their sign-in to. With `write:team` or `write:all` on contacts, set a colleague's address to their own and sign in as them |
| the company link (`parentcustomerid`) | move themselves into another company's `team` |
| any column a join step follows | change whose a row is |
| the field a `create_default` binds | re-point it after create — the default applies on create only |
| `join.domain_field` on account | decide who may self-register into that company |

Keep `write:team` and `write:all` on the contact route out of
`default_permissions` entirely.

**Every writable lookup needs a resolvable `lookup_table`.** On `me` and `team`
writes the API checks that the row a lookup points at belongs to the caller —
but only when `lookup_table` names a route this scope publishes, with a join
path for that tier. A lookup without one is written unchecked. And `write:all`
is unscoped here too — there is no check on that tier, so whoever holds it can
point a lookup at any row.

**`fields` is the exposure.** Anyone who can read a route can `select` and
`filter` on every column in `fields`, whatever `default_select` says — on
`public_read` routes too, and even a `lookup`-only grant can filter on them to
infer what it can't select. Declare what the portal shows or writes and nothing
else: no internal notes, risk or safeguarding flags, staff-only comments.

**`description` is API documentation.** It is what a developer (or a model
scaffolding a UI) sees when discovering the route. "Case title" is useful;
"title" is not.

**`default_select` is what a caller gets when it sends no `?select`.** A
caller's own `?select` wins on every route, single-record `GET` included (only a `fetch_xml` list ignores it), so
`default_select` decides only the no-argument case — which is the case a detail
page usually hits. Leave a column out and the list looks correct while the
detail view comes back with that field empty, which reads as a data problem
rather than a config one. Put everything the default request depends on in it,
long text columns included. A live route's `defaultFields` is a list tuned for
*its* UI, not yours: `case` omits `description` for exactly this reason, so
copying it wholesale imports the bug. Never leave it as `[]`: an empty list is
read as "no projection", not "no columns".

**An `expand` is as exposed as its parent.** It returns its `field` blocks from
whatever row the lookup points at, with no join or filter of its own, on every
tier including `public`. Expanding `ownerid` to a staff member's name may be
fine; their email address is published to every caller who can read the
parent. Always list the fields — an expand with none returns the whole related
row.

**`fetch_xml` replaces the join steps and `filters`** on the list endpoint. Rows
are scoped only by `{{contactid}}` / `{{accountid}}` placeholders inside the
template, and the caller's `select` and `filter` are ignored. A template with
no placeholder returns the same rows on `me`, `team`, `all` and `public` —
whatever join steps the route also declares. Reach for it only when a join
can't express the query, and review it as a security change.

**A child route sees everything its join reaches.** Notes or activities joined
through the case return every note on the case, including the ones staff wrote
for each other, and `write` on that route lets a citizen edit them. Filter the
route to what is meant for the customer if the organisation marks it, grant
`create` rather than `write`, or don't publish it.

**`filters` defaults to `["statecode eq 0"]`** — active rows only, and it is
invisible in a config that does not mention it. Override it with an explicit
`filters = []` and a comment whenever closed records must stay readable: a help
desk where a resolved ticket still has to open, or the rcportal opportunity
route. Inheriting the default silently hides half the data.

**`lookup_search_contains`** switches a lookup column from `startswith` to
`contains` matching. Set it explicitly on every route (`[]` when unused) — the
provider reads it back as an empty list rather than null, so leaving it out
produces a permanent one-line diff.

## Ordering and re-publishing

`permissions_sync` must apply **after** every route it references. Wire it with
both `depends_on` and a `triggers` hash so a changed table definition forces the
defaults to be re-published:

```hcl
triggers = {
  routes_hash = sha256(join(",", [
    dataversecontact_table.contact.id,
    dataversecontact_table.case.id,
  ]))
}

depends_on = [
  dataversecontact_table.contact,
  dataversecontact_table.case,
]
```

The API validates `defaults.json` against the routes it knows about, but
tolerates unknown route names with a warning — a defaults document may be
published just ahead of its table.

## The security pass — every route, before every apply

The API enforces exactly what this config says, on every request. So a scope
can plan cleanly, apply cleanly, work in the portal and still leak. Before
applying a new route, or a change to one, check:

| # | Check | Fails as |
|---|---|---|
| 1 | No `all`, and no action ending in `:all`, in `default_permissions` | Every row, to anyone who can sign in |
| 2 | `team` granted only where the account model really groups colleagues | Every citizen's rows, under a catch-all account |
| 3 | `fields` holds only what the portal shows or writes | Internal columns, selectable by every reader |
| 4 | Identity and ownership columns `read_only`: the sign-in column (`emailaddress1` or `contact_email_column`), every column `contact_filters` read, the company link, join-step columns, `create_default` fields, `join.domain_field` | A caller changing who they are or whose a row is |
| 5 | Every writable lookup has a `lookup_table` this scope publishes | Lookups pointed at other people's rows, unchecked |
| 6 | `default_select` not empty; every `expand` lists its fields, none revealing more than the parent should | Whole rows, or staff details, returned |
| 7 | No `fetch_xml`, or one scoped by `{{contactid}}` / `{{accountid}}` | The same rows for every caller |
| 8 | Notes and activities filtered to what the customer should see, granted `create` not `write` | Staff-only notes shown to, and editable by, the customer |
| 9 | `permission_group` only where the parent's audience may see the child | The child opened to every grant on the parent |
| 10 | `public_read` / `public_create` only where anonymous use is the point; `public_create` routes with no writable lookups | Data on the open internet; records attached to strangers |
| 11 | Custom APIs: every definition has `tiers`; `public` only for read-only data anyone may see; a `target` on anything acting on a record on `me` / `team`; every `"unchecked": true` and `callerParameters` justified | Anonymous actions; actions on other people's records |
| 12 | Self-registration: `domain_field` staff-only and free of shared domains | Strangers joining a company |
| 13 | `documents`: listed under their own permission with a fixed filter (e.g. `ShowOnPortal eq true`); `upload.columns` fixes what marks a citizen file; every library in `upload.libraries` or a fixed `library` has the declared columns | Staff documents shown to citizens; uploads failing in one library |
| 14 | Invites: no `invite` grant in a citizen scope unless citizens should send links; `invite_url` https with the token in the fragment; an invite-only route (and its documents subject) absent from `default_permissions` and in no `permission_group` | Citizens minting links; tokens in server logs; staff-only documents or fields opened to every customer |

After the apply, run the negative test for each new route:
`contact-admin tables test-query <route> --tier me --contact-id <a GUID matching
nobody>` must return no rows.

Defence in depth: the API reads Dataverse as one application user per scope.
Give it a security role covering what the scope's routes need rather than
System Administrator, so a route published by mistake can only reach what that
role allows.
