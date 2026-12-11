---
name: contact-api-reference
description: How the Dataverse Contact API works, for anyone writing or debugging a client against it — the /api/v2/{scope}/{tier}/{table} URL shape, the me / team / all / public tiers, which verbs exist on which routes (there is no DELETE), the permission string grammar and what it does and does not imply, the non-OData query dialect (select / top / orderBy / filter / expand, cursor paging), Entra External ID auth and email-claim contact resolution, the @truenorth-it/dataverse-client SDK, the whoami-first triage for 401 / 403 / 404 / an empty list, and the security boundary — what the server enforces on every request, what it takes on trust from a scope's config, and what is left to the client. Use when the user asks how the Contact API works, what a route returns, why a call is 403 or 404 or empty, why a write is refused with validation_failed or what the write rules (fixed, allowed, required) mean, how to filter or page or sort, how to authenticate a portal against it, what permission string to grant, or how to call it from TypeScript. Also use when they want a write to be async or queued ("make the feedback async", Prefer: respond-async, { queued: true }, a 202 instead of waiting for Dataverse), to add feedback or a rating to a portal or app, to have officers ask a resident for feedback with an invite, or to register a phone for push notifications. Also use for portal events: writing to Dataverse when people sign in — a row in a table on first sign-in or each visit, marking a contact as a portal user, recording their last visit or External ID, logging refused sign-ins, pointing a lookup at a reference row (a source system, a type) by its name or alternate key rather than a GUID that differs per environment — and why one didn't write. Also use when they ask whether a scope or portal is secure, who can see or change what, what an anonymous or contactless caller can reach, or what to test before go-live.
---

# contact-api-reference

The Dataverse Contact API puts a **citizen-facing** HTTP surface in front of
Microsoft Dataverse. A signed-in person gets their own rows, and only their own
rows, without the client ever sending a filter that could be tampered with. The
API resolves the caller to a Dataverse contact, rewrites every query to join
back to that contact, and enforces a permission string on every route.

This skill is the factual reference for that API: what the URLs are, what the
responses look like, and what the error you just got actually means. It does
not scaffold anything — see the sibling skills below for that.

## The URL shape

```
/api/v2/{scope}/{tier}/{table}[/{id}]
```

| Segment | What it selects |
|---|---|
| `{scope}` | The API partition — `default`, `helpdesk`, `fcc`, … Each scope has its own published tables, baseline permissions and per-person grants. It *can* have its own OIDC audience and Dataverse credentials, but a scope that sets neither inherits the default scope's — including accepting its tokens (`references/auth.md`). |
| `{tier}` | How rows are scoped to the caller: `me`, `team`, `all` or `public`. |
| `{table}` | The route name the scope publishes — usually, but not always, the Dataverse logical name. |

### The four tiers

| Tier | Rows returned | Auth |
|---|---|---|
| `me` | Rows reachable from the caller's contact along the table's `contactJoinPath`. `alternateContactJoinPaths` are OR'd in, so a row qualifies if **any** path reaches it. | Token + a matching Dataverse contact |
| `team` | Rows reachable along `teamJoinPath` — typically the caller's account, i.e. their colleagues' rows. | Token + a matching Dataverse contact |
| `all` | Every row in the table. No join is applied. | Token only — no Dataverse contact required |
| `public` | Unauthenticated. Read on tables published with `publicRead: true`; **create too**, on the few that also set `publicCreate: true`. | None |

**`me` is not `ownerid`.** It is a declared join path, configured per table. A
row you "own" in Dataverse is invisible at `me` if the join path does not reach
it, and a row you have never touched is visible if it does. When a `me` list
comes back empty, the join path is the first thing to check — not the data.

A route only serves `me` if it declares a contact join path, and `team` only if
it declares a team join path. Asking for a tier the route does not support is a
**404** naming the tier that will work — a configuration fact, not a permission
problem.

## The verb matrix

What is *absent* here matters as much as what is present:

| Verb | Path | Permission required |
|---|---|---|
| `GET` | `/{tier}/{table}` | `<subj>` / `<subj>:team` / `<subj>:all` |
| `POST` | `/me/{table}` | `<subj>:create` — the create route for a signed-in caller |
| `POST` | `/public/{table}` | **none** — unauthenticated and permission-free, but only where the table sets `publicCreate: true` |
| `GET` | `/{tier}/{table}/{id}` | the tier's read permission |
| `PATCH` | `/{tier}/{table}/{id}` | `<subj>:write` / `:write:team` / `:write:all` |
| `GET` | `/{tier}/lookup/{table}?search=` | `<subj>:lookup[:team\|:all]` |
| `GET` | `/{tier}/aggregate/{table}?aggregate=count&groupBy=` | the tier's read permission |
| `GET` | `/{tier}/changes/{table}?deltaToken=` | the tier's read permission |
| `GET` | `/{tier}/{table}/{id}/files` | the tier's read permission — tables with `files` only, never `public` (API 1.31.0+) |
| `POST` | `/{tier}/{table}/{id}/files/{fileId}/link` | the tier's read permission — returns a 5-minute download URL; file content is never in a response. See `references/routes.md` |
| `GET`/`POST` | `/{tier}/actions/{name}[/{id}]` | Custom APIs, on the tiers the API's definition lists (any other tier is a 404): `public` none, `me` `<name>:invoke`, `team` `<name>:invoke:team`, `all` `<name>:invoke:all`. `GET` = function, `POST` = action. The record goes in the path and is checked against the caller for that tier — see `references/routes.md` |
| `GET` | `/{scope}/me/whoami` | a valid token |
| `GET` | `/{scope}/schema[?table=]`, `/{scope}/openapi.json` | none |
| `GET` | `/{scope}/choices/{table}[/{field}]` | none — unless the route sets `publicChoices: false`, then any permission on that subject |
| `GET` | `/api/v2/_admin/scopes` | none — and note `_admin` comes **before** the scope |
| `GET` | `/api/v2/_admin/{scope}/table-manager/defaults` | `admin:{scope}` — returns `{scope, defaults, effective}` |

`<subj>` is the route's **permission subject**, which is usually the route name
but is the group name on any route that declares a `permissionGroup` — read it
off `/{scope}/schema`, do not assume it from the URL. See
`references/permissions.md`.

`POST` on `team` or `all` is **always** a 405, and on `public` it is a 405
unless that one table opted in with `publicCreate`. There is no other create
path.

**There is no `DELETE` anywhere on the data tier.** Record routes allow `GET`
and `PATCH` only; list routes allow `GET` and `POST` only. Deactivating a row is
a `statecode` write, not a delete — and for `incident` even that does not work
as a plain `PATCH`, because Dataverse requires the `CloseIncident` action. Do
not design a UI with a delete button and expect the API to grow one.

## Reference files

Load on demand, not upfront. Each is self-contained.

| When you are doing this | Read |
|---|---|
| Deciding or debugging what a caller is allowed to do | `references/permissions.md` |
| Writing a list query — filtering, sorting, paging, expanding | `references/querying.md` |
| Wiring sign-in, or a token is being rejected | `references/auth.md` |
| Calling the API from TypeScript — always on the latest SDK, with types from `dataverse-client generate` | `references/sdk.md` |
| Anything beyond the common routes — envelopes, headers, choices, changes, aggregate, files, SharePoint documents and uploads (library and folder are fields), invite links and their preset values | `references/routes.md` |
| A call is failing and you need to work out why | `references/troubleshooting.md` |
| Administering scopes, tables or per-user grants | `references/admin.md` |
| Making a write async (queued writes, `Prefer: respond-async`), feedback and ratings, asking for feedback with an invite, push to a resident's phone | `references/async-writes.md` |
| What the API writes to Dataverse when people sign in, visit, register or are turned away (portal events), or why it didn't | `references/events.md` |
| Judging whether a scope or client is safe — who can see or change what, what the server doesn't check, the tests to run before go-live | `references/security.md` |

## The five things that catch people out

Each is expanded in a reference file; these are the ones worth knowing before
you write a line of client code.

1. **`case:write` does not satisfy `case:write:team`.** Tiers imply *downwards*
   only, and only within the same operation. Write never implies read.
   → `references/permissions.md`
2. **The query dialect is not OData.** No `$` prefix, `filter` is
   space-separated `field operator value`, and there is no offset paging — a
   `skip` without a cursor is a 400 telling you to follow `page.next`.
   → `references/querying.md`
3. **The caller is matched to a contact by the lowercased `email` claim**, not
   `oid` and not `sub`. No matching contact means the token is fine and `/me`
   still 404s. → `references/auth.md`
4. **A scope with no published `defaults.json` grants nothing** — every route,
   reads included, answers `403 Missing required permission: <subject>`. This is
   the single most common reason a freshly created scope appears dead.
   → `references/permissions.md`
5. **Permissions are cached for 5 minutes.** A grant you just made is not live
   yet. Do not debug through that window.

## Where the security boundary is

The API enforces row scoping, permissions and column write rules on every
request, whatever the client does — but only as the scope declares them. So a
scope can be published that works and leaks. `all` in the baseline reaches every
token the scope accepts, including callers with no contact and — unless the
scope has its own audience — users of other portals. Every column in `fields`
can be selected by anyone who can read
the route. A column not marked `readOnly` is the caller's to write. And nothing
the browser does is a control. So when a customer says some data must **never**
be visible to a citizen, check that the scope enforces it (`fields`, expands,
`filters`), not the portal. `references/security.md` sets out which side of
the line each thing falls on, and the tests to run before go-live.

## First call against an unfamiliar deployment

In order, because each step tells you whether the next is worth attempting:

```bash
# 1. Which scopes exist? (public, no auth)
curl -s "$API_URL/api/v2/_admin/scopes"

# 2. What does this scope publish, and with what fields? (public, no auth)
curl -s "$API_URL/api/v2/$SCOPE/schema" | head -c 2000

# 3. Who does my token say I am, and did it find a contact?
curl -s -H "Authorization: Bearer $TOKEN" "$API_URL/api/v2/$SCOPE/me/whoami"

# 4. Only now, a real query.
curl -s -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v2/$SCOPE/me/case?top=5&orderBy=createdon:desc"
```

Step 3 is the important one. `whoami` is deliberately tolerant — it answers
`200` for a valid token even when no Dataverse contact matches, and returns the
resolved permission list. It separates "the token is wrong" from "the token is
fine but nothing links me to a contact", which are the two failures that look
identical from a `404`. See `references/troubleshooting.md`.

`/{scope}/schema` is also the right readiness probe. `/health` and
`/cache-stats` exist only on the container deployment, not on the Vercel
serverless one.

## Related skills

This skill is the shared factual layer. It deliberately does not repeat the
procedures in its siblings:

| For | Use |
|---|---|
| Defining a scope's tables, joins and baseline permissions as Terraform | the `dataverse-terraform` plugin |
| Scaffolding a React portal against a scope | the `dataverse-portal` plugin |

If the user is asking *how to configure* a scope, hand off. If they are asking
*how the thing behaves* — what a route returns, why a call failed, what a
permission string means — answer here.
