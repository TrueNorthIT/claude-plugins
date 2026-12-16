---
name: create-portal-terraform
description: Define, and explain, a Dataverse Contact API portal backend as Terraform — which tables are published as routes, which fields callers can read and write, how rows are scoped to the signed-in citizen, and the baseline permissions. Use when the user asks to create / write / generate Terraform for the portal API or for a scope, to codify or export an existing scope as Terraform, to import a scope into Terraform state, to provision a new scope with terraform apply, or to add a table / route / permission / custom API to an existing Contact API Terraform repo, or to say what a field may be written as (a fixed value, allowed values, a default, required, a length or range) or which SharePoint library uploads go to (e.g. "add the note API for the me route"), or to make a route's writes async / queued ("make the feedback async", queued_writes) or add a feedback or rating route that officers can ask for with an invite, or to give invites different rules from signed-in writes on the same table (an officer's upload invite to a staff-only Private library while customers' own uploads go to Shared, or an invite to change a field the portal can't), or to write to Dataverse when people sign in — a row in a table on first sign-in or each visit, mark a contact as a portal user, record their last visit or External ID, log refused sign-ins, or set a lookup to a reference row (an issuing system, a type, a category) by its name / alternate key so the same config works in dev, test and prod without per-environment GUIDs (portal events, `events_json`) — it discovers the scope's Dataverse tables, columns and custom APIs (binding, bound table, parameters) from the deployment rather than guessing them. Also use to explain, review, document or hand over an existing Contact API Terraform config — "what does this scope expose", "who can see X", "what will this apply do", reviewing a change for whether it widens access, or checking whether a scope is secure before go-live. Works against the public TrueNorthIT/dataversecontact provider.
---

# create-portal-terraform

A Contact API **scope** is a portal's whole backend: the Dataverse tables it
publishes as routes, the fields each route exposes, how every row is scoped back
to the signed-in citizen, and what an authenticated caller may do. This skill
puts all of that in Terraform, so a portal backend can be reviewed in a pull
request, reproduced in a new environment in minutes, and torn down cleanly. It
also reads a config back in plain English, because "who can see whose records"
is the question the HCL exists to answer and the one it answers least legibly.

The provider is public: `TrueNorthIT/dataversecontact` on registry.terraform.io.

## Three modes

Work out which one applies before doing anything else:

| The user wants… | Mode | Start at |
|---|---|---|
| an existing scope (built by hand, Table Manager, or an earlier apply) in Terraform | **adopt** | step A1 |
| a scope that does not exist yet | **build** | step B1 |
| to understand a config that already exists — review it, hand it over, or check who can see what | **explain** | step C1 |

If the user hasn't said, list the scopes and ask. It takes one call, and the
listing is public:

```bash
curl -s "$DATAVERSE_CONTACT_API_URL/api/v2/_admin/scopes"
```

Adopt is almost always the right answer for an existing portal, and it is the
one that pays off immediately — it is a single command and the result is
verifiable.

## Reference files

Load on demand, not upfront:

| When you are doing this | Read |
|---|---|
| Writing or editing any resource, including SharePoint `documents`, uploads and `invites` | `references/provider-reference.md` |
| Deciding how a route should be scoped or permissioned, and the security pass before every apply | `references/patterns.md` |
| Invites that need different rules from signed-in writes (another library, other fields) | *Different rules for invites: a second route* in `references/patterns.md` |
| Writing to Dataverse when people sign in, visit, register or are turned away (`events_json`) | *Portal events* in `references/patterns.md`, and `events_json` in `references/provider-reference.md` |
| Explaining, reviewing or handing over a config | `references/explaining.md` |

The provider's own `examples/` directory is stale — it shows a `schema_json`
attribute on `dataversecontact_table` that no longer exists. Use the reference
file instead.

Paths like `scripts/export-scope.mjs` below are relative to **this skill's own
directory**, not the user's project — invoke them with the skill's absolute path.

## Prerequisites

They differ by mode. **Explaining a config needs nothing at all** — no
credentials, no network, not even Terraform installed:

| Doing this | Needs |
|---|---|
| Explaining, reviewing or documenting a config (mode C) | Nothing. It is a read of the `.tf` files in front of you |
| Scaffolding a new scope (`--new`, step B1) | Nothing |
| Writing or editing resources by hand | Nothing to write; credentials only to apply |
| Exporting a live scope (step A1) | The API URL and a way to sign in |
| `plan`, `apply`, `import`, `destroy` | Terraform ≥ 1.0 on PATH, the API URL and a way to sign in |

- **API base URL** as `DATAVERSE_CONTACT_API_URL`, e.g.
  `https://api.dataverse-contact.tnapps.co.uk`.
- **A way to sign in** (provider 1.8.0+, which every config this skill writes
  requires). Either of:
  - **`az login`** as someone with System Customizer (or System Administrator)
    in the scope's Dataverse. Used whenever no key is set; the provider and
    `scripts/export-scope.mjs` ask the API which tenant and Dataverse to get the
    token for. In a pipeline the equivalent is an app registration signing in
    through workload identity federation (`ARM_USE_OIDC`, see
    `references/provider-reference.md`).
  - **The admin connection key**, byte-identical to `ADMIN_CONNECTION_KEY` on
    the API deployment, exported as `DATAVERSE_CONTACT_CONNECTION_KEY`. When set
    it always wins. One key administers every scope on that deployment, so
    treat it as a deployment-wide secret: it belongs in `.env` (gitignored),
    never in a `.tf` file.

For the `curl` and `contact-admin` calls below, set `ADMIN_TOKEN` once: the key
if there is one, otherwise an `az` token for the scope's Dataverse (its
`apiScope` in the scopes listing, without `/.default`):

```bash
ADMIN_TOKEN="${DATAVERSE_CONTACT_CONNECTION_KEY:-$(az account get-access-token \
  --resource "<Dataverse URL>" --query accessToken -o tsv)}"
```

When there's no key and `az` can't sign in (not logged in to that tenant, or the
account lacks the role), stop and say so. Never invent a key. Don't use the
`contact-admin login` key in the provider: it is a different credential.

**Never ask for a key to answer a question the files already answer.** "What
does this scope expose", "who can see quotes", "does this PR widen access" are
all answerable from the config alone. Asking for production credentials to read
a repo is both unnecessary and a bad habit to model.

---

## Mode A — adopt an existing scope

### A1. Export it

```bash
node scripts/export-scope.mjs --scope <scope> --out <dir>
```

Reads the scope's published tables, custom APIs and `defaults.json` through the
admin API and writes a complete repo: `main.tf`, `variables.tf`, `outputs.tf`,
`run.sh`, `import.sh`, `.env.example`, `.gitignore`, `README.md`, and a
`schemas/` directory for any custom APIs. Read-only — it publishes nothing.

It skips built-in routes and says so. Those come from the API's own filesystem
config, not from blob storage, so Terraform has no business owning them.

### A2. Adopt the live state

```bash
cd <dir>
cp .env.example .env        # key optional: left blank, it signs in with az
bash import.sh
bash run.sh plan
```

### A3. Read the plan carefully

A correct adoption looks like this:

```
Plan: 1 to add, 0 to change, 0 to destroy.
```

The one addition is `dataversecontact_permissions_sync` — it cannot be
imported, because publishing defaults is an action rather than a queryable
object. Applying it re-publishes the `defaults.json` the export just read back,
so the write is identical to what is already live.

Anything else in the plan is a real finding — report it rather than applying
over it:

| In the plan | What it means |
|---|---|
| a table **to add** | the route is built-in, or was published after the export |
| a table **to change** | the generated HCL doesn't match live config — investigate before applying |
| a custom API `~ schema_json … # whitespace changes` | benign: state holds the API's compact JSON, the file is pretty-printed. One apply re-publishes identical content and settles it permanently |
| anything **to destroy** | stop. An export never justifies a destroy |

Only apply once the plan is understood. `bash run.sh apply` publishes for real.

---

## Mode B — build a new scope

### B1. Scaffold

```bash
node scripts/export-scope.mjs --scope <scope> --new --out <dir>
```

Writes the same repo shape around a starter `main.tf` containing a working
`contact` route and a `permissions_sync` block. No API call, no key needed.

### B2. Discover the schema — never write a field name from memory

Column names, types, join paths and create-defaults all come off the live
deployment. A guessed field name produces HCL that plans cleanly and then 400s;
a guessed join path produces something worse — a `200` with an empty list,
which looks like missing data rather than a wrong config.

Take the first of these that applies.

**1. The API already serves this table as a built-in route.** The best case, and
it covers `contact`, `case`, `account` and the rest of the default scope. One
GET returns the whole shape, and it needs **no credentials at all**:

```bash
curl -s "$DATAVERSE_CONTACT_API_URL/api/v2/default/schema?table=case"
```

You get `primaryKey`, `dataverseLogicalName`, `filters`, `defaultFields`,
`createDefaults`, and `fields[]` with each column's `type`, `readOnly` and
`isDefault` — plus the part that earns the call on its own:

| In the response | Maps to |
|---|---|
| `contactScope.joinPath` | `contact_join_step` |
| `contactScope.alternateJoinPaths` | `alternate_contact_join_path` |
| `teamScope.joinPath` | `team_join_step` |
| `createDefaults[]` | one `create_default` block each |

Those are the security boundary. Copy them; do not re-derive them, and do not
reason about which lookup "should" be the right one when the deployment will
tell you.

**2. The table is published on some scope already.** Same document, any scope:

```bash
curl -s "$DATAVERSE_CONTACT_API_URL/api/v2/<scope>/schema?table=<route>"
```

**3. Neither — the API has never served this table.** Only now fall back to
Dataverse metadata, through the `contact-admin` CLI. `ADMIN_TOKEN` (the key or
an `az` token, see Prerequisites) is enough as `CONTACT_ADMIN_TOKEN`; a
workforce Entra login (`contact-admin login`) works too:

```bash
npm install -g @truenorth-it/contact-admin
export CONTACT_ADMIN_TOKEN="$ADMIN_TOKEN"
contact-admin discover entities --url "$API_URL" --scope "$SCOPE" --json
contact-admin discover entity <logicalName> --url "$API_URL" --scope "$SCOPE" --json
contact-admin discover children <parentLogicalName> --url "$API_URL" --scope "$SCOPE" --json
```

Say which of the three you used. "I read it off the deployment" and "I recalled
it" are very different claims about a join path, and only one of them is
checkable.

> **A built-in's field list is not a template to copy wholesale.** Built-in
> routes are served from the API's own filesystem config, which may declare
> things the provider path cannot. `case` lists the polymorphic navigation
> properties `customerid` and `ownerid`; put either in `fields` and the apply
> fails with a state-consistency error about a dropped field. Its `defaultFields`
> is tuned for its own UI too, and omits `description`. Take the join paths and
> the create-defaults verbatim — filter the field list.

### B2b. Discover a custom API — never write a parameter from memory

The same rule for custom APIs. "The note API" is not a unique name, and a
guessed parameter list publishes and then fails at call time. The deployment
lists every custom API in the scope's Dataverse — plus the built-in messages
(`CloseIncident`, `ExpandCalendar`) — with the binding, the bound table and
each parameter's type, using `ADMIN_TOKEN`:

```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "$DATAVERSE_CONTACT_API_URL/api/v2/_admin/<scope>/discover-custom-apis"
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "$DATAVERSE_CONTACT_API_URL/api/v2/_admin/<scope>/discover-custom-apis?uniqueName=<uniqueName>"
```

(or `contact-admin discover apis [search]` / `contact-admin discover api
<uniqueName>` with a CLI recent enough to have them; the admin MCP tool is
`discover_custom_apis`). Match the user's words against `uniqueName`,
`displayName` and `description`. One clear match — use it and say which.
Several, or none — list the candidates and ask; don't pick the nearest name.

Then read the shape off the result, not off the name:

| In the result | Means | In `schema_json` |
|---|---|---|
| `bindingType: "entity"`, `boundEntityLogicalName: X` | bound to X | `target = { table: <the route on X> }` |
| `bindingType: "global"`, a `guid`/`entityReference` param naming a record the caller owns | unbound on a record | `target = { table, recordIdPath: "<param>" }` |
| `bindingType: "global"`, a `string` param the plugin resolves as a reference number (ticket number, case ref) | unbound on a record, named by key | `target = { table, recordIdPath: "<param>", recordKey: "<column>" }` — check the column has an alternate key; if not, say so before writing it |
| a `guid` param that is the caller | caller-scoped | `callerParameters = { "<param>": "contactId" }` (or `accountId`) |
| any other `guid`/`entityReference`/`entity` param | a decision | ask; `"unchecked": true` only for reference data, said in review |
| a flag or code the caller mustn't choose (`IsPrivate`, a source/channel, a staff-only status) | fixed by the definition | `fixedParameters = { "<param>": <value> }` (API 1.30.0+), parameter still declared. Not a `default`, which the client can override |
| a required input that nearly always takes one value | convenience | `"default": <value>` on the parameter (API 1.30.0+); the client may still send its own |
| `requestParameters[]`, `responseProperties[]` | the call's signature | copy `uniqueName`, `displayName`, `type`, `logicalEntityName`, `isOptional` verbatim |

Don't copy `isFunction`, `bindingType` or `boundEntityLogicalName` into the
definition for an API Dataverse holds in `customapis` — publishing fills them
in. Only a built-in message or classic action declares them (*Custom APIs* in
`references/patterns.md`).

**`target.table` must be a route the scope already publishes**, because the
ownership check is that route's join. If the bound table or the record
parameter's table isn't a route yet, add it first (B2, B3), then the API.

**The tier is in the request.** "for the me route" means `tiers = ["me"]` and
`"<route>" = ["invoke"]` in `default_permissions`; "for colleagues" means
`team` and `invoke:team`. Never `public` for an API that names a record, and
never `invoke:all` in defaults.

### B3. Write one resource per route

Follow `references/provider-reference.md` for the attribute surface and
`references/patterns.md` for the modelling decisions. For each route decide, in
this order:

1. **What the route is** — `dataverse_table` (entity set), `primary_key`,
   `route_name`.
2. **How a row belongs to a person** — `contact_join_step`, and
   `team_join_step` if colleagues should see it. This is the security boundary;
   get it right before anything else. An ownerless child gets a reverse join
   through its parent, never `["all"]`.
3. **What callers may see and write** — `fields` (with `read_only` on
   everything a citizen must not PATCH) and `default_select`. Every column in
   `fields` can be selected by anyone who can read the route, so declare only
   what the portal uses. Where the brief limits **what** a citizen may write
   (a fixed origin, a subset of statuses, a required title, the library an
   upload lands in), add write rules (`fixed`, `allowed`, `default`,
   `required`, lengths, range; `upload.allowed`) per *Write rules* in
   `references/patterns.md`. Never leave that to the portal.
4. **What callers may do** — the route's entry in `default_permissions`. That
   entry reaches every token the scope accepts, not just this portal's users:
   never `all`, nor any action ending in `:all` (`write:all`, `lookup:all`, `invoke:all`…).
5. **Custom APIs it backs** — give each `tiers` and a `target` naming this
   route (or `callerParameters`), per *Custom APIs* in `references/patterns.md`.
   A custom API without `tiers` is legacy; don't write new ones.
6. **What could go wrong** — run the route through *The security pass* at the
   end of `references/patterns.md`. The API enforces exactly what the config
   says, so a route can plan, apply and work in the portal and still leak:
   a writable sign-in column (`emailaddress1`, or the scope's
   `contact_email_column`), a writable column the scope's `contact_filters`
   read, a lookup with no `lookup_table`, an `expand`
   that publishes a staff email, notes that include staff-only ones.

### B4. Plan, apply, verify

```bash
cd <dir>
cp .env.example .env        # key optional: left blank, it signs in with az
bash run.sh plan
bash run.sh apply
```

Then prove the routes actually answer, rather than trusting the apply:

```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "$DATAVERSE_CONTACT_API_URL/api/v2/_admin/<scope>/table-definitions" | head -c 400
```

Answering is half of it. Prove each `me` route also keeps strangers out — a
contact id that matches nobody must get nothing back:

```bash
CONTACT_ADMIN_TOKEN="$ADMIN_TOKEN" \
  contact-admin tables test-query <route> --tier me \
  --contact-id 3f2a8c1e-0000-4000-8000-000000000000 \
  --url "$DATAVERSE_CONTACT_API_URL" --scope <scope> --json
```

Any rows mean the route is returning the table rather than the caller's slice
of it — usually a `fetch_xml` without placeholders, which replaces the join.
Stop and fix it; it is not a data problem.

---

## Mode C — explain a config

Use this when the user asks what a config does, wants a review before applying,
is handing the repo to someone else, or asks a narrower question like "who can
see quotes?" or "what would this apply actually change?".

### C1. Read the source of truth

Read the `.tf` files themselves — not the API, and not this skill's examples.
The config is what a reviewer is being asked to approve, and it may differ from
what is live.

This needs no credentials and no network. A freshly cloned repo, a PR diff, or
a config for a deployment you have no access to can all be explained in full,
because everything the *scope* decides about who sees what is in the HCL. Two
things that also matter are not: per-person grants (rows in Dataverse) and
whether the scope has its own OIDC audience (a deployment setting). Say so
when they bear on the answer.

The one exception is *"does this match what's actually deployed?"*, which is a
different question. Answering it needs the key: run `bash run.sh plan` and read
the diff, rather than comparing two things by eye. Say which question you are
answering — a config review is not a drift check.

### C2. Work through `references/explaining.md`

It carries the route-by-route method, the plain-English rendering of join
paths, the permission vocabulary, and the list of constructs to flag every time
(`all` — above all in `default_permissions`, `team`, `public_read`,
`public_create`, `fetch_xml`, `filters = []`, `create_default`, writable
identity columns, lookups without `lookup_table`, `expand`, notes routes,
`permission_group`, custom APIs on `public` or without `tiers`, `callerParameters`
and `unchecked` parameters, self-registration settings).

### C3. Answer at the altitude asked

- **"Explain this config"** → the full write-up: purpose, route table, security
  boundary, flagged lines, what an apply would do.
- **"Who can see X?"** → that route's permission entry, its join path in one
  sentence, and whether anything widens it. Don't dump the whole scope.
- **"What will this apply do?"** → run `plan` and read it back in English.
  Nothing here touches citizen data; it republishes route definitions and the
  scope's `defaults.json`.
- **"Review this PR"** → what changed, and specifically whether it widens who
  can see or change what. A description tweak is routine. Stop on: a
  permission or `public_*` change; a `read_only` removed; a column added to
  `fields` (every reader can select it); a new `expand`, `fetch_xml` or join
  step; a custom API's `tiers` widened, its `target` loosened, a parameter
  marked `unchecked`, or `public` added — especially to clear a 401, which is a
  portal sending no token, not a scope that is too strict.
- **"Is this scope secure?"** → *The security pass* in
  `references/patterns.md`, item by item, quoting the line behind each answer.
  Say plainly what a config can't tell you: per-person grants live in
  Dataverse, not the HCL, and whether a route really filters is only proven by
  the `test-query` negative test against the deployment.

Quote the `main.tf` lines you are describing. An explanation that can't be
traced to a line is a guess, and on access control a plausible guess is worse
than saying you're unsure.

---

## Editing an existing Terraform repo

Adding a route to a repo that already exists is the common follow-up. Discover
the new table's schema first (step B2) — the surrounding config being correct is
no evidence at all about a table it has never described. Then three things must
stay in step, and forgetting the third is the usual bug:

1. the new `dataversecontact_table` resource,
2. its entry in `default_permissions` (unless it uses `permission_group` or is
   `public_read`),
3. the new resource's `id` in both `triggers` and `depends_on` on
   `permissions_sync` — otherwise the defaults are not re-published and the
   route answers 403 despite a clean apply.

Then put the new route through *The security pass* (`references/patterns.md`)
— the rest of the config having passed it says nothing about a route it has
never seen. Run `terraform fmt` before finishing.

**Adding a custom API** — "add the note API for the me route" — is the same
three things with a `dataversecontact_custom_api` in place of the table:

1. discover it (B2b) and write `schemas/<uniqueName>.customapi.json` from the
   result, with `tiers` from the request and a `target` (or `callerParameters`)
   naming a route already in the repo — add that route first if it isn't;
2. the `dataversecontact_custom_api` resource, `depends_on` the target route's
   table resource;
3. `"<api route>" = ["invoke"]` (or `invoke:team`) in `default_permissions`,
   and the new resource's `id` in `triggers` and `depends_on` on
   `permissions_sync`.

Plan, apply, and call it once on its tier with a record the caller owns and one
they don't — the second must be refused.

**Writing to Dataverse when people sign in** — "show on the contact that they're
a portal user", "store their External ID", "log refused sign-ins" — is
`events_json` on `permissions_sync` (provider 1.14.0+, Contact API 1.64.0+), not
a route. Follow *Portal events* in `references/patterns.md`:

1. find the columns and tables in the customer's Dataverse (B2's discovery —
   never a name from memory). The API doesn't create them: if they don't exist,
   say which to add to the customer's own solution, and stop there;
2. write `events_json = jsonencode({ … })` with the API's camelCase keys
   (`firstSignIn`, `setColumns`, `upsertRow`…) and values such as `"{now}"`,
   `"{contact}"`, `"{externalId}"`. A lookup to **reference data** (an issuing
   system, a type, a category) is named by its alternate key,
   `{ key = { new_name = "Entra External ID" } }` (Contact API 2.11.0+), never by
   a GUID or a per-environment variable of one: the GUID differs in every
   environment, the key doesn't. The referenced table needs an Active alternate
   key on exactly those columns; if you can't tell it has one, say so, and let
   the apply prove it;
3. plan and apply: the API checks every table and column against Dataverse on
   save, so a wrong name fails the apply, and its warnings show on the apply.
   A lookup named by key fails the apply when the key isn't Active or no row
   has that value in this environment: tell the user which key or row to add
   to their own solution, rather than swapping in a GUID.
   Then sign in once and look at the contact.

## Failure modes worth recognising

| Symptom | Cause |
|---|---|
| `403 Missing required permission: <route>` on every call, reads included | no published `defaults.json` — `permissions_sync` is missing or was never applied |
| provider state-consistency error mentioning a dropped field | a polymorphic navigation property (`customerid`, `parentcustomerid_account`) was declared in `fields`. Use it in joins and `expand` only |
| `401`/`403` from the provider with a key set | `connection_key` isn't byte-identical to `ADMIN_CONNECTION_KEY` on the deployment |
| `403 Not authorized to administer scope` with no key | signed in fine, but that person or app registration lacks System Customizer in the scope's Dataverse (an app registration must be an application user there) |
| `no connection key is set, so the provider signs in with Azure CLI, and couldn't…` | `az` isn't signed in to the scope's tenant (`az login --tenant <id>`), or the user meant to use the key and it isn't exported in this shell |
| `Missing System.AccessToken` in Azure DevOps | the step's `env` lacks `SYSTEM_ACCESSTOKEN: $(System.AccessToken)` |
| a one-line `lookup_search_contains = [] -> null` diff that never goes away | the attribute is omitted from config; set it explicitly, `[]` if unused |
| `company_model { … }` fails to parse | it is a nested attribute, not a block: `company_model = { … }` |
| apply fails publishing `permissions_sync` with `contains unknown action` | a typo in `default_permissions` — the API rejects the whole document rather than publish it |
| `test-query --tier me` for a contact that matches nobody returns rows | the route isn't filtering by caller — usually `fetch_xml` without `{{contactid}}`, which replaces the join. Fix before anyone uses it |
| a portal gets `401` calling a custom API | the portal called it through `client.public`, which sends no token, and the API isn't on the `public` tier. Call it on its tier (`client.me.invoke…`); don't add `public` |
| a custom API answers `404 … not available on the me tier` | `tiers` doesn't list the tier the portal calls. Add it to `tiers` (and the matching `invoke` grant), or call the tier it lists |
| publishing a custom API fails with a 400 saying `recordKey` isn't an active alternate key | add a single-column key on that column in Dataverse (*Tables → <table> → Keys*), wait for its status to be Active, apply again. Don't work around it with an `unchecked` parameter |
| publishing a custom API fails with a 400 naming `target`, `recordIdPath`, `callerParameters` or `unchecked` | the API's save rules — see *What publishing refuses* in `references/provider-reference.md` |
| a field "saves" with a 200 but never changes | it is `read_only`; the API drops it silently from create and PATCH |
