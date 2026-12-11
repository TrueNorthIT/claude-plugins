# `TrueNorthIT/dataversecontact` — provider reference

Complete surface of the Terraform provider, taken from the v1.1.1 schema plus
later additions. Require **v1.8.0 or later** for new configs, so they can sign
in without the admin key. Never go below v1.1.1: earlier versions fail apply with "Provider produced
inconsistent result" whenever a lookup omits `bind_field`, `lookup_search_contains`
is omitted, or a field is added (v1.0.x), and a failed create taints the table.

Registry: <https://registry.terraform.io/providers/TrueNorthIT/dataversecontact>

```hcl
terraform {
  required_providers {
    dataversecontact = {
      source  = "TrueNorthIT/dataversecontact"
      version = ">= 1.8.0, < 2.0.0"
    }
  }
}

provider "dataversecontact" {
  api_url        = var.api_url        # or DATAVERSE_CONTACT_API_URL
  connection_key = var.connection_key # optional; or DATAVERSE_CONTACT_CONNECTION_KEY
}
```

### Signing in (v1.8.0+)

A run signs in one way. With a connection key set, the provider sends it and
ignores everything else, exactly as before 1.8.0. Without one it signs in with
Microsoft Entra ID, in this order: `use_oidc` (a pipeline's workload identity
federation), `use_msi` (the machine's managed identity), `use_cli` (your
`az login`, on by default). It reads azurerm's `ARM_*` variable names.

For Entra, the provider asks the API (`GET /_admin/scopes`, public) which tenant
and Dataverse each scope signs in to, so neither is configured. The identity
needs **System Customizer** (or System Administrator) in each scope's
Dataverse: a person as a Dataverse user, a pipeline's app registration or a
managed identity as an **application user**. A scope the API doesn't list yet
signs in as `default`.

| Provider argument | Notes |
|---|---|
| `api_url` | Base URL, e.g. `https://api.dataverse-contact.tnapps.co.uk`. Env: `DATAVERSE_CONTACT_API_URL`. |
| `connection_key` | Optional, sensitive. Sent as `Authorization: Bearer <key>` on every admin call. Must be **byte-identical** to `ADMIN_CONNECTION_KEY` on the API deployment. Env: `DATAVERSE_CONTACT_CONNECTION_KEY`. When set, it always wins. |
| `api_key` | Deprecated alias for `connection_key`. Don't use in new configs. |
| `use_oidc` | Sign in through workload identity federation: an Azure DevOps service connection (with `ado_pipeline_service_connection_id`), GitHub Actions, or a token in `ARM_OIDC_TOKEN` / `ARM_OIDC_TOKEN_FILE_PATH`. Needs `client_id`. Env: `ARM_USE_OIDC`. |
| `client_id` | The app registration (or user-assigned managed identity) to sign in as. Env: `ARM_CLIENT_ID`. |
| `ado_pipeline_service_connection_id` | Azure DevOps service connection ID. The step must map `SYSTEM_ACCESSTOKEN: $(System.AccessToken)` and run in a task that names the connection (`AzureCLI@2`). Env: `ARM_ADO_PIPELINE_SERVICE_CONNECTION_ID` or `ARM_OIDC_AZURE_SERVICE_CONNECTION_ID`. |
| `use_msi` | Sign in with the machine's managed identity (own tenant only). Env: `ARM_USE_MSI`. |
| `use_cli` | Sign in with `az login`. Default `true`. Env: `ARM_USE_CLI`. |
| `tenant_id` | Only used when the API doesn't say which tenant a scope signs in to. Env: `ARM_TENANT_ID`. |

The key administers **every** scope on that deployment and skips the Dataverse
role check, so it is a deployment-wide secret. An Entra sign-in is a named
person or app, limited to the environments where it has the role. The
provider's [Signing in guide](https://registry.terraform.io/providers/TrueNorthIT/dataversecontact/latest/docs/guides/authentication)
has the Azure DevOps and GitHub Actions pipeline YAML.

Azure DevOps step, for reference:

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: <service connection name>
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: terraform init && terraform apply -auto-approve
  env:
    DATAVERSE_CONTACT_API_URL: https://api.dataverse-contact.tnapps.co.uk
    ARM_USE_OIDC: "true"
    ARM_CLIENT_ID: $(dataverseClientId)
    ARM_ADO_PIPELINE_SERVICE_CONNECTION_ID: $(dataverseConnectionId)
    SYSTEM_ACCESSTOKEN: $(System.AccessToken)
```

## `dataversecontact_table`

Publishes a Dataverse table as an API route. Saves a draft and publishes it in
a single apply.

### Attributes

| Attribute | Required | Notes |
|---|---|---|
| `scope` | yes | Forces replacement when changed. |
| `route_name` | yes | URL segment, e.g. `case`. Forces replacement. |
| `dataverse_table` | yes | OData **entity set** name, e.g. `incidents`. |
| `primary_key` | yes | e.g. `incidentid`. |
| `default_select` | yes | Columns returned when the caller doesn't pass `select`. Never `[]` — an empty list means "no projection", not "no columns". It does not limit exposure: a caller can `select` anything in `fields`. |
| `lookup_fields` | yes | Columns returned by the `/lookup` route. |
| `fields` | yes | Map keyed by Dataverse **logical name** — see below. |
| `dataverse_logical_name` | no | Derived by singularising `dataverse_table` when omitted. |
| `required_permission` | no | Defaults to `route_name`. |
| `description` | no | Shown in table listings. |
| `icon` | no | e.g. `incident.svg`. |
| `permission_group` | no | Share one permission with another route — see `patterns.md`. |
| `aliases` | no | Extra route names that resolve here. |
| `lookup_search_contains` | no | Lookup columns matched with `contains` instead of `startswith`. Omitting it and writing `[]` are equivalent (v1.1.1+; older versions drift or fail apply when it is omitted). |
| `filters` | no | Always-on filter expressions. Server default `["statecode eq 0"]`. |
| `fetch_xml` | no | FetchXML template for list queries. **Replaces the join steps and `filters`** on the list endpoint — rows are scoped only by `{{contactid}}` / `{{accountid}}` in the template, and one without them returns the same rows on every tier the route serves (`public` too, if `public_read`). See `patterns.md`. |
| `queued_writes` | no | Provider v1.13.0+, API 1.60.0+. Operations (`create`, `update`) a client may ask to have queued with `Prefer: respond-async` / SDK `{ queued: true }`: answered 202 at once, written in the background. Takes effect only with a write queue on the deployment (`WRITE_QUEUE`); otherwise the write is synchronous. See `patterns.md`, "Async feedback". |
| `public_choices` | no | Default `true`. Choice/option-set values readable unauthenticated. |
| `public_read` | no | Default `false`. Route readable on the public tier — every column in `fields`, every `expand`, and every row its `filters` allow, by paging. |
| `public_create` | no | Default `false`. Unauthenticated POST allowed. No caller, so `create_default` binds nothing and lookups go unchecked. Does not need `public_read`. |
| `files` | no | Provider v1.5.0+, API 1.31.0+. Downloadable files on the rows, served as 5-minute links (`GET /{tier}/{route}/{id}/files`, `POST …/files/{fileId}/link`), never inline. `content`, `file_name`, `mime_type`, `size` name the columns. Add `table`, `primary_key`, `parent_column` (all three) when the files are rows of a child table. See `patterns.md`. |

Computed: `id` (`{scope}/{route_name}`), `source` (`published` / `built-in`),
`field_count`.

### `fields`

```hcl
fields = {
  incidentid  = { type = "string", description = "Case ID", read_only = true }
  title       = { type = "string", description = "Case title" }
  statuscode  = { type = "choice", description = "Status", read_only = true }
  primarycontactid = { type = "lookup", description = "Primary contact", lookup_table = "contact", read_only = true }
}
```

`primarycontactid` decides whose the case is, so it is read-only; a
`create_default` binds it on create. (A polymorphic navigation property such as
`customerid` doesn't belong in `fields` at all — see `patterns.md`.)

| Key | Notes |
|---|---|
| `type` | One of `string`, `number`, `datetime`, `boolean`, `lookup`, `choice`. |
| `description` | Required — it is the API's field documentation, not a comment. |
| `read_only` | Dropped silently from create **and** PATCH bodies — there is no create-only setting. Everything without it is writable by whoever holds `write` / `create`. |
| `lookup_table` | For `lookup`: **route name** of the target table (an alias or the logical name also resolves). It is also what lets the API check, on `me` / `team` writes, that the row a caller points at is theirs — a writable lookup without it, or naming a route this scope doesn't publish, is written unchecked. |
| `value_field` | For polymorphic lookups: the underlying OData value column. |
| `bind_field` | For aliased fields: navigation property used for `@odata.bind` writes. Optional — if omitted the API derives it from the attribute's Dataverse SchemaName (e.g. `abc_project` → `abc_Project`). Needs v1.1.1+; older versions fail apply when a lookup omits it. |
| `fixed`, `default`, `allowed`, `required`, `min_length`, `max_length`, `min`, `max` | **Write rules** (provider v1.12.0+, Contact API 1.58.0+). See *Write rules* below. |

#### Write rules: what a caller may write to a field

The server holds every write to the field to these, on REST, MCP and invite
links, so a portal can't get round them. All optional; a field with none
behaves as before.

| Key | Type | Meaning |
|---|---|---|
| `fixed` | string | The API writes this value on every create. A caller may send only this value, and can't change it on update. Stands alone: no other rule beside it. |
| `default` | string | Written on a create that leaves the field out. The caller may send another allowed value. |
| `allowed` | list(string) | The values a caller may send. On a `string` field an entry may use `*` for any characters (`"Comp*"`), case ignored. Nothing else is special: no regex, no `?`. |
| `required` | bool | A create must end with a value (sent, preset by an invite, or `default`). An update can't clear it. |
| `min_length`, `max_length` | number | Text length, `string` fields only. |
| `min`, `max` | number | Range, `number` fields only. |

Values are written as strings, as in `documents.upload.columns`, and sent typed
by the field's `type`: a `choice` takes the option's **value** (`"3"`, not its
label), a `boolean` `"true"`/`"false"`, a `number` a number.

```hcl
fields = {
  title          = { type = "string", description = "Case title", required = true, max_length = 200 }
  caseorigincode = { type = "choice", description = "Origin", fixed = "3" }                          # Web
  casetypecode   = { type = "choice", description = "Type", allowed = ["1", "2"], default = "1" }   # Question, Problem
  estimate       = { type = "number", description = "Estimate", min = 0, max = 10000 }
}
```

- **No rules on a `lookup`.** `create_default` binds a lookup to the caller.
- **`fixed` may sit on a `read_only` field**: the caller can't send it, and the
  API writes it. Every other rule needs a writable field.
- **A wrong value is refused at save**: a `default` outside its own `allowed`,
  a `*` on a choice, `min` above `max`, a choice value that isn't a whole number.
- What a refused write looks like to a portal, and what `/schema` and the
  generated types show, is in the `contact-api-reference` skill.

### Blocks

```hcl
contact_join_step { table = "contacts", from = "contactid", key = "contactid" }
team_join_step    { table = "accounts", from = "parentcustomerid_account", key = "accountid" }

alternate_contact_join_path {
  step { table = "...", from = "...", key = "..." }
}

create_default {
  field      = "tn_Citizen"   # navigation property / lookup field — keep its column read_only (or out of fields)
  bind_to    = "contact"      # "contact" or "account"
  entity_set = "contacts"     # entity set for the @odata.bind URL
}

parent_table {
  table               = "servicebooking"
  navigation_property = "tn_Booking"
}

expand {
  lookup_field  = "parentcustomerid_account"
  related_table = "account"
  field { name = "name", type = "string", description = "Account name" }
}
```

Join-step arguments: `table`, `from`, `key` (all required — pass `key = ""`
where there is none), `reverse` (optional bool) and `match` (optional, reverse
steps only, provider v1.5.0+): a map of column to the option-set values the
related row must have, compiled into the same `any()` lambda, e.g.
`match = { participationtypemask = [1, 2, 3, 4] }`. Steps are **ordered**; each
hop walks from the previous table to the next.

A `create_default` overwrites the caller's value on an authenticated create
only, so the column it binds should be either absent from `fields` or
`read_only = true` there. Writable, the caller can PATCH it afterwards. And if
`fields` exposes it under a different name from the default's `field`, the
default can't overwrite it: both binds go to Dataverse on create, so either
the caller's value lands or the create fails on the conflicting binds. An `expand` returns its `field`
blocks from whatever row the lookup points at, with no scoping of its own and
on every tier — list fields explicitly, and only ones anyone who can read the
parent may see.

### `documents` and `invites` (SharePoint files and one-time links)

A record's SharePoint folder is published **like a child table of the record**,
with its own permission, fields, filters and fixed values. Invites let a
council ask someone with no account to do one thing, once.

```hcl
resource "dataversecontact_table" "case" {
  # …
  invites = ["update"]            # one-time links that change named columns of one case

  documents {
    permission = "casedocuments"  # its own subject: reading a case doesn't list its files
    # folder   = "Public"         # optional: serve this sub-folder of each case's folder
    columns    = { ShowOnPortal = "boolean", Source = "string", Title = "string" }  # declared library columns
    filters    = ["ShowOnPortal eq true"]                                          # always applied

    upload {
      # Fixed on every upload: declared columns, and (Contact API 1.48.0) where the
      # file goes, folder below the case's folder and library by URL name.
      columns = { ShowOnPortal = "true", Source = "Resident" }
      # columns = { ShowOnPortal = "true", Source = "Resident", folder = "Evidence", library = "Proof" }
      invites   = true                  # one-time upload links
      libraries = ["Evidence"]          # 1.48.0: the libraries an invite's library may be (not with a fixed library)
      # allowed = { library = ["*-Shared-*"], folder = ["", "Photos*"] }  # 1.58.0: see below (not with libraries)
      # max_bytes  = 5242880
      # extensions = ["pdf", "jpg", "png"]
    }
  }
}

resource "dataversecontact_table" "casenotes" {
  # …
  invites = ["create"]            # one-time links that add one note to a case
}

resource "dataversecontact_permissions_sync" "this" {
  invite_url = "https://portal.example.gov.uk/invite#token={token}"  # https, token in the fragment
  default_permissions = {
    casedocuments = ["me"]        # list; add "create" to let signed-in citizens upload
  }
}
```

- Every listed document has `id`, `name`, `library` (1.48.0), `folder`,
  `isFolder`, `mimeType`, `size`, `createdon`, `modifiedon` and the declared
  columns. `folder` and `library` are built-in, so don't declare them in
  `columns`.
- **Every library uploads can reach needs the declared columns.** A fixed
  column missing in a library gives a 503 there and the file is deleted again.
- A fixed `folder` stops a caller sending their own. A fixed `library` can't
  sit beside `libraries`: the API refuses the save.
- **`upload.allowed` (provider v1.12.0+, Contact API 1.58.0+)** says which of
  the record's libraries and folders an upload may use, as names or `*`
  patterns (`""` is the top folder):
  - `library`: a signed-in upload, which names no library, goes to the record's
    **one** folder in a matching library instead of its first. None matching is
    a 409 `upload_library_not_found`, several a 409 `upload_library_ambiguous`,
    both at upload start. A folder is made only when the list is **one exact
    name**; a pattern only picks from folders the record already has. An
    invite's preset library must match and have a folder (row mode, so
    `invite_library` isn't needed beside it). Not with `libraries` or a fixed
    `columns.library`.
  - `folder`: the folders a caller or invite may put a file in (`"Photos"`,
    `"Evidence*"`), written with no spaces or slashes at either end, or the
    plan never settles. Not with a fixed `columns.folder`.
  - Keep it in step with `filters`: `allowed = { library = ["*-Shared-*"] }`
    beside `filters = ["library contains '-Shared-'"]`. The API warns
    (`documents-upload-library-hidden`) when an allowed library is one the
    route's own filter hides.
- Needs: document management on for the table in Dataverse; the API's service
  principal with Sites.Selected Write on the site; its app user with Create on
  Document Location; a CORS rule on the downloads storage allowing PUT.
- **Version gate:** never apply `upload.allowed` or a field's write rules to
  an API older than 1.58.0, nor `upload.columns.folder`, `.library` or
  `upload.libraries` to an API older than 1.48.0. It refuses them as unknown
  settings, and the table drops out of the scope.
- Sending an invite through the API needs `<subject>:invite` plus the
  do-it-yourself permission at that tier (e.g. `casenotes = ["invite", "create"]`).
  Officers send them from Dataverse (`cpa_SendInviteEmail`, role *Portal Invite
  Sender*), so a citizen scope usually grants no `invite` at all.
- An invite can **preset values** the invitee sees but can't change: a note's
  `subject`, a document's `Title`, `library` and `folder`. That's per invite,
  not Terraform. See the Contact API reference skill, `routes.md`.

## `dataversecontact_custom_api`

Registers a Dataverse Custom API as a callable route.

```hcl
resource "dataversecontact_custom_api" "expand_calendar" {
  scope       = var.scope
  route_name  = "expand-calendar"
  schema_json = file("${path.module}/schemas/ExpandCalendar.customapi.json")
}
```

`schema_json` is the CustomApiHint document. Its `tiers` decide which URLs
the API answers on — `/api/v2/{scope}/{tier}/actions/{routeName}[/{id}]` for
each tier listed — and the URL's tier decides the check:

| Tier | Caller needs | The record in the path must |
|---|---|---|
| `public` | nothing | — (anyone may call it) |
| `me` | `{routeName}:invoke` and a contact | belong to the caller's contact, through `target` |
| `team` | `{routeName}:invoke:team` and a company account | belong to the caller's selected company, through `target` |
| `all` | `{routeName}:invoke:all` | exist and pass `target.filters` |

```json
{
  "routeName": "expand-calendar",
  "dataverseUniqueName": "ExpandCalendar",
  "isFunction": true,
  "bindingType": "entity",
  "boundEntitySetName": "calendars",
  "tiers": ["public"],
  "requestParameters": [
    { "uniqueName": "Start", "type": "datetime" },
    { "uniqueName": "End", "type": "datetime" }
  ]
}
```

`expand-calendar` is public because it is a read-only function that turns a
resource calendar into free slots — data an anonymous visitor to a booking page
is meant to see. That is the bar for `public`; publish anything else on `me`,
`team` or `all`.

`ExpandCalendar` declares its binding because it's a built-in message — see
"The binding comes from Dataverse" below.

Computed: `id`, `source`, `dataverse_unique_name`, `is_function`,
`binding_type` (the last two as Dataverse reports them).

> **Rollout.** `tiers`, `target` and `callerParameters` need an API release
> that has them (API / SDK 1.26.0). An older deployment reads a definition with
> `tiers` as a legacy one with **no ownership check**, and one with only
> `tiers: ["public"]` as not public. Don't publish tiered definitions to a
> scope any older deployment serves. A public one can keep
> `"publicInvoke": true` alongside `tiers: ["public"]` — both releases read
> that the same way.

### The binding comes from Dataverse

Whether an API is a function or an action, whether it's bound, and to which
table, are read from Dataverse's `customapis` table when the definition is
published. For those APIs, **leave `isFunction`, `bindingType`,
`boundEntityLogicalName` and `boundEntitySetName` out**; a definition that
states one differently from Dataverse is refused with a 400 naming the field. A
bound API is called on its `target` table's entity set, which must be the table
Dataverse binds it to; with no target the set comes from the table's metadata.

Built-in messages (`CloseIncident`, `ExpandCalendar`) and classic process
actions aren't in `customapis`, so their definitions still declare
`isFunction` and `bindingType` — plus `boundEntitySetName`, or a `target`, when
bound. A wrong entity set there still can't run the API on another table:
Dataverse answers a bound call on the wrong set with a 404.

The provider never refreshes `schema_json` from the server, so the fields the
API fills in don't show as drift.

### The CustomApiHint schema in full

`schema_json` is hand-written, so this is the complete field set. There is no
HCL schema to validate it, but the API refuses a definition that breaks the
rules below when it is published, so the apply fails rather than publishing it.

| Field | Required | Notes |
|---|---|---|
| `routeName` | yes | URL segment under `/{tier}/actions/{routeName}`. Also the permission subject. |
| `dataverseUniqueName` | yes | The Custom API's unique name in Dataverse — used in the OData URL. Dataverse's own messages (`CloseIncident`, `ExpandCalendar`) work too. |
| `isFunction` | only if not in `customapis` | `true` = GET, read-only. `false` = POST, has side effects. Read from Dataverse otherwise. |
| `bindingType` | only if not in `customapis` | `global` (service root), `entity` (bound to one record), `entityCollection` (bound to a set). Read from Dataverse otherwise. |
| `boundEntityLogicalName` | no | Logical entity name, e.g. `calendar`. Read from Dataverse when it's in `customapis`. |
| `boundEntitySetName` | only for a bound API not in `customapis`, without a `target` | Entity set name, e.g. `calendars`. Otherwise taken from the `target` table or the entity's metadata. |
| `tiers` | yes, for new definitions | `public`, `me`, `team`, `all` — the URLs the API answers on. Without it the definition is legacy (below). |
| `target` | for `me` / `team` on a record | The record the API acts on and how ownership is checked — below. |
| `callerParameters` | no | `{ "<param>": "contactId" }` or `"accountId"` — parameters the server fills from the verified caller. |
| `fixedParameters` | no | `{ "<param>": <value> }` — parameters the server always sends with this value, overwriting the client's (API 1.30.0+). Needs `tiers`. |
| `displayName` | no | Defaults to `dataverseUniqueName`. |
| `description` | no | Shown in discovery and the OpenAPI document. |
| `requiredPermission` | no | Defaults to `{routeName}:invoke`; only its subject is used — the tier comes from the URL. |
| `publicInvoke` | no | Legacy spelling of `tiers: ["public"]`. |
| `requestParameters` | no | Inputs. Defaults to `[]`. A tiered API passes on only these. |
| `responseProperties` | no | Outputs. Defaults to `[]`. |
| `ownershipCheck` | no | Legacy only, and refused alongside `tiers` — use `target`. |

Each parameter is `{ uniqueName, displayName, type, description?,
logicalEntityName?, isOptional?, unchecked?, default? }`. `default` (API
1.30.0+) is sent when the client leaves the parameter out; the client can
still send its own. Valid `type` values: `boolean`,
`datetime`, `decimal`, `entity`, `entityCollection`, `entityReference`, `float`,
`guid`, `integer`, `money`, `picklist`, `string`, `stringArray`.

### Three shapes

Custom APIs are **not row-scoped** the way tables are; `target` is what stops a
caller acting on someone else's record. The record always goes in the URL, so
the record Dataverse acts on is the record that was checked.

**Bound to a record** — the path id is the bound record. `target` must be a
route on the table Dataverse binds the API to, with no `recordIdPath`
(`tn_EscalateCase` is bound to `incident`; the `case` route is on `incidents`):

```json
{
  "routeName": "escalate-case",
  "dataverseUniqueName": "tn_EscalateCase",
  "tiers": ["me", "team"],
  "target": { "table": "case" }
}
```

**Unbound, acting on a record** — the path id is written into the parameter
`recordIdPath` names, in the shape its type needs (a guid, an entity reference,
or an `…@odata.bind` field); a body naming a different record is a 400.
`CloseIncident` is a built-in message, so it declares its binding:

```json
{
  "routeName": "close-incident",
  "dataverseUniqueName": "CloseIncident",
  "isFunction": false,
  "bindingType": "global",
  "tiers": ["me", "team"],
  "target": {
    "table": "case",
    "recordIdPath": "IncidentResolution.incidentid@odata.bind",
    "filters": ["statecode eq 0"]
  },
  "requestParameters": [
    { "uniqueName": "IncidentResolution", "displayName": "Resolution", "type": "entity" },
    { "uniqueName": "Status", "displayName": "Status", "type": "integer" }
  ]
}
```

**Unbound, caller-scoped** — no record; the server fills the caller's ids. The
API itself must filter by them:

```json
{
  "routeName": "my-upcoming-bookings",
  "dataverseUniqueName": "tn_MyUpcomingBookings",
  "tiers": ["me"],
  "callerParameters": { "CitizenId": "contactId" },
  "requestParameters": [
    { "uniqueName": "CitizenId", "displayName": "Citizen", "type": "guid" }
  ]
}
```

**Named by a reference number (API 1.29.0+)** — when the plugin finds the
record by a reference column (`ticketnumber`, `lcc_caseref`) rather than its
GUID, add `recordKey`. The URL may then carry that value or the GUID; the
server finds the record in the query that checks the caller and writes the
reference number, read from that record, into a `string` parameter (the GUID
into a `guid` / `entityReference` parameter, or as the bound record):

```json
{
  "routeName": "add-case-note",
  "dataverseUniqueName": "lcc_AddCaseNote",
  "tiers": ["me", "team"],
  "target": { "table": "case", "recordIdPath": "CaseRef", "recordKey": "ticketnumber" },
  "requestParameters": [
    { "uniqueName": "CaseRef", "displayName": "Case reference", "type": "string" },
    { "uniqueName": "Note", "displayName": "Note", "type": "string" }
  ]
}
```

The column needs a **single-column alternate key** with an Active index —
Terraform doesn't create it; it belongs in the customer's solution. Without
it the apply fails with a 400 that says what to add. Don't suggest marking
the parameter `unchecked` and passing the reference in the body instead:
nothing would tie it to the record that was checked.

**Values the definition supplies (API 1.30.0+)** — two ways, deliberately
different. A parameter's `default` is sent only when the client leaves it out,
so the caller stays in control: a convenience. `fixedParameters` are always
sent and overwrite whatever the client sent, like `callerParameters`: a
control. A custom API that declares a flag a citizen must never choose
(`IsPrivate`, a source or channel code, a staff-only status) gets it in
`fixedParameters`, still declared in `requestParameters` because Dataverse
requires it:

```json
{
  "routeName": "add-case-note",
  "dataverseUniqueName": "lcc_AddCaseNote",
  "tiers": ["me", "team"],
  "target": { "table": "case", "recordIdPath": "CaseRef", "recordKey": "ticketnumber" },
  "fixedParameters": { "IsPrivate": false },
  "requestParameters": [
    { "uniqueName": "CaseRef", "displayName": "Case reference", "type": "string" },
    { "uniqueName": "Note", "displayName": "Note", "type": "string" },
    { "uniqueName": "IsPrivate", "displayName": "Is private", "type": "boolean" },
    { "uniqueName": "Source", "displayName": "Source", "type": "string", "default": "portal" }
  ]
}
```

Both apply on every tier, `public` included, and a function gets them in its
URL. Write the value as the JSON type the parameter takes — `false`, not
`"false"`. Don't publish either to a scope an older deployment serves: it
ignores both, so the client's value reaches Dataverse.

`target.table` names a published route in the scope; the check then uses that
route's own contact and account paths (multi-hop and reverse joins included)
and its filters, plus `target.filters`. For a table that isn't a route, declare
it inline instead — `dataverseTable`, `primaryKey`, `contactColumn` (for `me`;
an array is OR'd), `accountColumn` (for `team`), `recordIdPath`, `filters`.

### What publishing refuses

- `isFunction`, `bindingType` or the bound table stated differently from
  Dataverse; or, for an API that isn't in `customapis`, `isFunction` /
  `bindingType` left out (and, when bound, both `boundEntitySetName` and a
  `target`).
- A bound API whose `target` isn't the table Dataverse binds it to, or that sets
  `target.recordIdPath`.
- An unbound `target` without `recordIdPath`, or a `recordIdPath` /
  `callerParameters` entry that isn't a declared request parameter. On a
  function, `recordIdPath` must be a top-level `guid` / `entityReference` /
  `string` parameter.
- `me` or `team` with neither a `target` nor a matching `callerParameters` entry
  (`contactId` for `me`, `accountId` for `team`); a bound API on `me` / `team`
  without a `target`; a target route with no contact path (for `me`) or account
  path (for `team`), or a lake route.
- `public` together with `target` or `callerParameters`.
- A `guid` / `entityReference` / `entity` / `entityCollection` parameter the
  server doesn't fill, on any non-public tier — unless it is marked
  `"unchecked": true`. Mark one only when any record really is acceptable there.
- A `target.recordKey` that isn't a text column with an active single-column
  alternate key, is the primary key, or sits on an inline target.
- A `fixedParameters` value or `default` that doesn't suit the parameter's type
  (`true`/`false` for `boolean`, a whole number for `integer` / `picklist`, a
  number for `decimal` / `float` / `money`, a string for `string`, an ISO 8601
  string for `datetime`, a GUID string for `guid`, a list of strings for
  `stringArray`, actions only), or one on an `entity` / `entityReference` /
  `entityCollection` parameter — records come from the URL or the caller.
- `fixedParameters` naming an undeclared parameter, the `recordIdPath`
  parameter or a `callerParameters` entry, or a fixed parameter that also has a
  `default`; a `default` on the `recordIdPath` parameter or a caller parameter.
  A fixed `guid` counts as checked for the `unchecked` rule; a default one
  doesn't.
- `ownershipCheck` alongside `tiers`; `target`, `callerParameters` or
  `fixedParameters` without `tiers`.

A `target.table` that isn't published yet is accepted, so the API and its table
can apply in either order; calls answer 500 until the table exists. A
`depends_on` on the table closes that window.

### Legacy definitions (no `tiers`)

Definitions written before tiers keep working: `publicInvoke: true` means
`public`; anything else answers on `/{tier}/actions` for the tiers its
`ownershipCheck` can check (`me` with a `contactColumn`, `team` with an
`accountColumn`, and `all`), and on the deprecated `/public/actions/{name}` at
the caller's highest grant. When adopting one, convert it: `ownershipCheck`
becomes `target` (same fields), list the `tiers`, and tell the portal that the
record now goes in the URL.

A function (`isFunction: true`) is called with `GET`, and the API assumes it
changes nothing. Make sure the Dataverse side agrees — above all on `public`,
because any web page can fire an anonymous `GET` from an image tag.

## `dataversecontact_permissions_sync`

Publishes the scope's `defaults.json` — the baseline permissions every
authenticated caller gets. Despite the name it syncs nothing to an identity
provider; the Auth0 code it was named for is gone.

**This resource is not optional.** A scope with no published `defaults.json`
grants nothing: every route answers `403 Missing required permission: <route>`,
reads included.

```hcl
resource "dataversecontact_permissions_sync" "scope" {
  scope               = var.scope
  allow_self_register = true

  company_model = {
    strategy = "parent-account"
  }

  join = {
    strategy      = "domain-list"
    domain_field  = "new_portaldomains"
    require_match = true
  }

  default_permissions = {
    contact = ["me", "write"]
    case    = ["me", "team", "write", "create"]
  }

  triggers   = { routes_hash = sha256(join(",", [dataversecontact_table.case.id])) }
  depends_on = [dataversecontact_table.case]
}
```

| Attribute | Notes |
|---|---|
| `scope` | Forces replacement when changed. |
| `default_permissions` | Map of route name → action list. Valid actions: `me`, `team`, `all`; `write`, `write:team`, `write:all`; `create`, `create:team`, `create:all`; `lookup`, `lookup:team`, `lookup:all`; `invoke`, `invoke:team`, `invoke:all`. An unrecognised action is rejected when the defaults are published (a 400), so the apply fails rather than publishing a broken scope. **Reaches every token the scope accepts** — callers with no contact (who can still use `all`), and other portals' users unless the scope has its own audience — so never put `all`, or any action ending in `:all`, here — `invoke:all` included, which opens `/all/actions/…`, where a custom API checks only that the record exists. |
| `allow_self_register` | Default `false`. Lets a signed-in caller with no contact self-provision via `POST /me/register` — with the email from their token — and receive `default_permissions` at once. |
| `company_model` | Nested **attribute** (`= { … }`, not a block). `strategy` is `parent-account` or `associated-accounts`; the latter takes `associated_accounts = { relationship, account_id_field, account_name_field, fetch_xml }`. |
| `join` | Nested **attribute**. `strategy` (only `domain-list` today), `domain_field`, `require_match`. The `domain_field` column decides who may join each company: keep it staff-maintained, `read_only` (or absent) on every route, and free of shared or consumer domains — the API refuses only a short built-in list such as gmail.com. |
| `contact_email_column` | **v1.2.0+.** The contact column people sign in with, as a logical name (`emailaddress2`, `cr123_portalemail`). Omitted, it's the API's default: `CONTACT_EMAIL_COLUMN` on the deployment if set, else `emailaddress1`. Sign-in matches the token's email on it, `POST /me/register` and `create_contact` write the address there, and the API refuses updates that would change it. Lowercase logical names only, checked at plan. Fill it on existing contacts before switching — switching changes which contact each person signs in as. |
| `contact_filters` | **v1.4.0+.** List of OData conditions a contact must also meet to sign in, all of which must hold, written like a table's `filters`: `["cpa_portaluser eq true"]`. A contact with the email that fails them is **not enabled**: every call answers `403` with `code: "contact_not_enabled"`, `POST /me/register` refuses instead of creating a second contact, and a self-registered contact that fails them can't get in either. The API runs them against the scope's contacts before saving, so a filter Dataverse can't run fails the apply. Up to 10, 500 characters each. |
| `events_json` | **v1.14.0+, Contact API 1.64.0+.** Portal events: what the API writes to Dataverse when something happens to a person that only it sees. A JSON object, written with `jsonencode({ … })`, in the API's own shape (camelCase keys, values keep their types). Events: `firstSignIn`, `visit` (at most once per `atMostEvery`, default `"8h"`), `registered`, `joinedCompany`, `signInRefused`. Actions per event: `setColumns` (the contact), `setAccountColumns` (the company acted for), `createRow = { table, columns }` (a row each time), `upsertRow = { table, key, columns, onCreate }` (one row per key, no alternate key needed). Values: literals, or `"{now}"`, `"{contact}"`, `"{account}"`, `"{email}"`, `"{externalId}"`, `"{issuer}"`, `"{scope}"`, `"{channel}"`, `"{event}"`, `"{reason}"`, `"{correlationId}"`; for a lookup, a fixed row id, or a reference row named by its alternate key, `{ key = { new_name = "Entra External ID" } }` (Contact API 2.11.0+: the same in every environment, where a GUID isn't; needs an Active alternate key on exactly those columns of the table the lookup points at). The API checks every table and column against Dataverse on save (a 400 `events_invalid` fails the apply) and refuses anything that decides who signs in; its warnings show on the apply. See *Portal events* in `patterns.md`. |
| `triggers` | Map of strings — change any value to force a re-publish. |

Computed: `id` (the scope name), `permission_count`.

```hcl
  # Mark a contact as a portal user the first time, and keep one row per person
  # (and company contact) with their External ID, updated on each visit.
  events_json = jsonencode({
    firstSignIn = {
      setColumns = { new_portaluser = true, new_portalfirstsignin = "{now}" }
    }
    visit = {
      atMostEvery = "8h"
      upsertRow = {
        table    = "new_portalidentity"
        key      = ["new_externalid", "new_contact"]
        columns  = {
          new_externalid    = "{externalId}"
          new_issuer        = "{issuer}"
          new_contact       = "{contact}"
          new_lastseen      = "{now}"
          # A reference row by its alternate key: the same in every environment.
          new_issuingsystem = { key = { new_name = "Entra External ID" } }
        }
        onCreate = { new_firstseen = "{now}" }
      }
    }
  })
```

`company_model` and `join` are nested attributes, not blocks. Writing
`company_model { strategy = "…" }` is a syntax error.

## Data sources

Three, all read-only. Useful for wiring one config to another, or for asserting
what is live without leaving Terraform.

```hcl
# Every scope on the deployment
data "dataversecontact_scopes" "all" {}
# → .scopes : list(string)

# One route's published schema
data "dataversecontact_table" "case" {
  scope      = var.scope
  route_name = "case"
}
# → .schema_json, .source ("published" | "built-in" | "draft"),
#   .dataverse_table, .dataverse_logical_name, .required_permission,
#   .primary_key, .field_count

# Every route in a scope
data "dataversecontact_table_definitions" "all" {
  scope = var.scope
}
# → .definitions : list of { route_name, source, description, dataverse_table,
#   dataverse_logical_name, required_permission, primary_key, field_count }
```

`dataversecontact_table` (the data source) exposes `schema_json`, which the
*resource* no longer has — reading a route back gives you JSON, but writing one
is native HCL.

## What the config produces at runtime

### The scope is part of every URL

Scope is the **first path segment** after `/api/v2`, on both planes:

```
/api/v2/{scope}/{tier}/{route}          ← citizen-facing
/api/v2/_admin/{scope}/table-manager/…  ← admin (what this provider calls)
/api/v2/_admin/scopes                   ← the one global admin op
```

So `rcportal`'s case list is `/api/v2/rcportal/me/case`, and `citizenbooking`'s
is `/api/v2/citizenbooking/me/case` — same provider, same deployment, different
scope, entirely separate route tables and permissions. A scope is the unit of
isolation between portals for routes and permissions — not for sign-in. Unless
it sets its own `{SCOPE}__OIDC_AUDIENCE` on the deployment, it accepts the same
tokens as every other scope there, so another portal's users reach its
`default_permissions`.

(The API also accepts an older shape where the scope arrives as a `?scope=`
query parameter from a Vercel rewrite and the path carries no scope segment.
Both reach the same handlers. Write new links against the path form.)

Two consequences for Terraform:

- **`scope` forces replacement.** It carries `RequiresReplace` on all three
  resources. Changing `var.scope` on an existing config does not rename
  anything — it destroys every route in the old scope and creates them in the
  new one, and destroy here is a permanent delete. To move a portal between
  scopes, apply the new scope first and retire the old one deliberately.
- **One repo, one scope** is the convention across every portal in the stack:
  `var.scope` with a default, `SCOPE` in `.env`, and `run.sh` exporting it as
  `TF_VAR_scope`. Routes from two scopes in one config would work, but nothing
  in the repo layout expects it.

### Endpoints a published route gains

A published route becomes a set of endpoints under `/api/v2/{scope}/{tier}/…`,
where tier is one of `me`, `team`, `all` or `public`:

| Endpoint | Does |
|---|---|
| `GET /api/v2/{scope}/{tier}/{route}` | List, scoped by the tier's join path |
| `POST /api/v2/{scope}/{tier}/{route}` | Create (needs `create`; `create_default` bindings applied) |
| `GET` / `PATCH /api/v2/{scope}/{tier}/{route}/{id}` | Single record |
| `GET /api/v2/{scope}/{tier}/lookup/{route}` | Type-ahead over `lookup_fields` |
| `GET /api/v2/{scope}/{tier}/aggregate/{route}` | Aggregates |
| `GET /api/v2/{scope}/{tier}/changes/{route}` | Dataverse change-tracking delta |
| `GET /api/v2/{scope}/choices[/{route}[/{field}]]` | Option-set values — governed by `public_choices` |

The `public` tier is deliberately narrower: list, single record and
`/public/actions/{name}` (for custom APIs published on `public`) only. It rejects `lookup` and `aggregate` outright, so
`public_read` never hands an anonymous caller a type-ahead over your data. It
does let them `select` and `filter` on every column in `fields`, read every
configured `expand`, and page through every row the route's `filters` allow.

**A custom API answers on `/api/v2/{scope}/{tier}/actions/{routeName}[/{id}]`**
for each tier in its `tiers` — `GET` for a function, `POST` for an action. A
tier it doesn't list is a 404, so the grant and the URL have to agree: a
`close-incident = ["invoke"]` default opens `/me/actions/close-incident/{id}`
only. The table route names `actions`, `lookup`, `aggregate`, `changes`,
`whoami`, `companies`, `claimable-companies` and `register` are reserved for
these segments.

One trap catches portals: the SDK's `client.public.invokeFunction` /
`invokeAction` send no token, so calling a non-public API through them is a 401.
The fix is for the portal to call it on its tier (`client.me.invoke…`), not for
the scope to make the API public. A change that adds `public` to `tiers` (or
sets `publicInvoke`) to clear a 401 is a change to stop on.

Scope-level endpoints the `permissions_sync` settings govern:

| Endpoint | Governed by |
|---|---|
| `GET /api/v2/{scope}/me/whoami` | always available to an authenticated caller |
| `POST /api/v2/{scope}/me/register` | `allow_self_register` |
| `GET /api/v2/{scope}/me/companies` | `company_model` |
| `GET /api/v2/{scope}/me/claimable-companies` | `join` (domain matching) |

Also served per scope: `GET /api/v2/{scope}/schema`,
`GET /api/v2/{scope}/openapi.json`, and an MCP endpoint at
`/api/v2/{scope}/mcp` — all of which reflect whatever this Terraform published.

## Publish lifecycle

What an apply actually does, in order:

1. Each `dataversecontact_table` **saves a draft and publishes it** in one call.
   There is no separate publish step to remember, and no half-applied state.
2. Publishing writes `published/{scope}/{entity}/{route}.schema.json` to blob
   storage; `permissions_sync` writes `published/{scope}/defaults.json`.
3. The API invalidates its registry cache on publish. That cache otherwise has
   a **5-minute TTL**, so on a multi-instance deployment other instances can
   serve the previous definition for up to five minutes.
4. `terraform destroy` is **permanent for the route definition**. Deleting a
   `dataversecontact_table` unpublishes it, moves it to the recycle bin, *and*
   permanently deletes it — three calls, no safety net left behind. The
   Dataverse table and its rows are untouched; the published schema is gone and
   has to be re-applied to come back. Say this plainly before anyone destroys a
   scope they care about.

Nothing in this provider reads, writes or deletes citizen data. It manages
configuration only.

## Import

`dataversecontact_table` and `dataversecontact_custom_api` import with
`{scope}/{route_name}`:

```bash
terraform import 'dataversecontact_table.case' 'myscope/case'
```

`dataversecontact_permissions_sync` **cannot be imported** — it is a publish
action, not a queryable object. It always shows as "1 to add" on the first plan
after adopting an existing scope; the apply re-publishes the same defaults.

## Admin endpoints behind the provider

Useful for reading a scope's current state without Terraform. All but the
scopes listing take `Authorization: Bearer <token>`: the connection key, or an
Entra token for the scope's Dataverse
(`az account get-access-token --resource <Dataverse URL> --tenant <tenant> --query accessToken -o tsv`).

| Endpoint | Returns |
|---|---|
| `GET /api/v2/_admin/scopes` | Public. Every scope on the deployment, plus `scopeAuth`: each scope's sign-in `authority` (ending in the tenant ID) and `apiScope` (its Dataverse URL + `/.default`). |
| `GET /api/v2/_admin/{scope}/table-definitions` | Every route's **full** schema — enough to generate HCL for the whole scope in one call. |
| `GET /api/v2/_admin/{scope}/table-manager/{route}` | One route's stored schema plus any draft. |
| `GET /api/v2/_admin/{scope}/custom-api-definitions` | Custom API routes, **resolved** (adds derived `apiType`, explicit nulls). |
| `GET /api/v2/_admin/{scope}/custom-api-manager/{route}` | The published bytes — use this one when writing `schema_json` files. |
| `GET /api/v2/_admin/{scope}/table-manager/defaults` | `{ defaults, effective }`. `defaults` is the blob overlay Terraform owns; `effective` merges in any filesystem baseline. |
| `PUT /api/v2/_admin/{scope}/table-manager/defaults` | What `permissions_sync` writes. |

## JSON ↔ HCL mapping

The API speaks camelCase JSON; the provider speaks snake_case HCL. When
translating a published schema by hand:

| JSON | HCL |
|---|---|
| `routeName` | `route_name` |
| `dataverseTable` / `dataverseLogicalName` | `dataverse_table` / `dataverse_logical_name` |
| `primaryKey` | `primary_key` |
| `requiredPermission` | `required_permission` |
| `permissionGroup` | `permission_group` |
| `defaultSelect` | `default_select` |
| `lookupFields` / `lookupSearchContains` | `lookup_fields` / `lookup_search_contains` |
| `fetchXml` | `fetch_xml` |
| `publicChoices` / `publicRead` / `publicCreate` | `public_choices` / `public_read` / `public_create` |
| `contactJoinPath[]` | repeated `contact_join_step` blocks |
| `teamJoinPath[]` | repeated `team_join_step` blocks |
| `alternateContactJoinPaths[][]` | repeated `alternate_contact_join_path { step … }` |
| `createDefaults[]` (`field`, `bindTo`, `entitySet`) | `create_default` (`field`, `bind_to`, `entity_set`) |
| `parentTable` (`table`, `navigationProperty`) | `parent_table` (`table`, `navigation_property`) |
| `expands[]` (`lookupField`, `relatedTable`, `fields[]`) | `expand` (`lookup_field`, `related_table`, `field` blocks) |
| join step `match` (`{ "participationtypemask": [1, 2] }`) | `match = { participationtypemask = [1, 2] }` |
| `files` (`table`, `primaryKey`, `parentColumn`, `content`, `fileName`, `mimeType`, `size`) | `files = { table, primary_key, parent_column, content, file_name, mime_type, size }` |
| `fields{}` (`readOnly`, `lookupTable`, `valueField`, `bindField`) | `fields` map (`read_only`, `lookup_table`, `value_field`, `bind_field`) |
| defaults: `permissions`, `allowSelfRegister`, `companyModel`, `join`, `contactEmailColumn`, `contactFilters` | `default_permissions`, `allow_self_register`, `company_model`, `join`, `contact_email_column`, `contact_filters` |
| defaults: `events` | `events_json = jsonencode({ … })`, keys left in camelCase inside it |

`scripts/export-scope.mjs` does this translation for a whole scope.
