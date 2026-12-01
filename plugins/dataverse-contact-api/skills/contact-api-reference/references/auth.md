# Authentication

Sign-in is **Microsoft Entra External ID** (CIAM). The API validates a bearer
token, extracts an email claim, and resolves that to a Dataverse contact. Every
authorisation decision after that is internal to the API — see
`permissions.md`.

## Discover the settings, do not hard-code them

Ask the deployment rather than copying values between environments:

```
GET {API_URL}/.well-known/oauth-protected-resource
```

```json
{
  "resource": "<api-app-guid>",
  "authorization_servers": ["https://<tenant>.ciamlogin.com/<tenant>/v2.0"],
  "bearer_methods_supported": ["header"],
  "idp_provider": "entra-external-id",
  "idp_issuer": "https://<tenant>.ciamlogin.com/<tenant>/v2.0",
  "idp_audience": "<api-app-guid>",
  "auth0_domain": "…", "auth0_issuer": "…", "auth0_audience": "…"
}
```

Read the `idp_*` fields. They are provider-neutral and are the ones that will
keep working. The `auth0_*` fields are still emitted, but purely for
backwards compatibility with older clients — they carry the same values and
should not be used in new work. The response is cached for a day.

`resource` is the **audience**, not the API's base URL — it is byte-for-byte the
same value as `idp_audience`. Expect either a bare GUID or the full
`api://<guid>` Application ID URI, depending on how the app registration was
set up; neither is a URL you can call.

### This document is deployment-wide, not per-scope

There is one `/.well-known/oauth-protected-resource` for the whole deployment
and it reports the **default scope's** auth configuration. It happens to be
right for most scopes, because an Entra scope that sets no `{SCOPE}__OIDC_*`
values inherits the default scope's — but a scope that sets its own
`{SCOPE}__OIDC_AUDIENCE` or `{SCOPE}__OIDC_ISSUER` does not, and discovery will
not tell you so.

| You are wiring | Trust discovery? |
|---|---|
| The `default` scope | Yes |
| Any other scope | Only after confirming it sets no `{SCOPE}__OIDC_AUDIENCE` / `{SCOPE}__OIDC_ISSUER` of its own |

The symptom is specific: sign-in succeeds, and every API call comes back
`401 Token validation failed`, because the token was issued for the default
scope's audience and this scope expects another.

The inheritance cuts the other way too. Every scope without an audience of its
own accepts the same tokens, so a user signed in to one portal can call any
such scope on the deployment and receive its defaults. A scope's own
`{SCOPE}__OIDC_AUDIENCE` is the only thing that keeps other portals' users out
of it entirely — see `security.md`.

There is a matching `/.well-known/oauth-protected-resource/_admin` for the admin
plane, which is a **different audience and a different token**. Do not point a
citizen-facing client at it.

## MSAL configuration

| Setting | Value |
|---|---|
| Authority | `https://<tenant>.ciamlogin.com/<tenant>` |
| `knownAuthorities` | `["<tenant>.ciamlogin.com"]` — **required**, MSAL will not trust a CIAM authority without it |
| Scope requested | `api://<api-app-id>/access_as_user` |
| Audience the API expects | `idp_audience` from discovery |

There is **one coarse OAuth scope**: `access_as_user`. There are no app roles,
no per-permission scopes and no group claims. Do not attempt to model portal
permissions as Entra scopes — the API will not look at them, and requesting a
scope it does not know about fails at the IdP.

### Redirect URIs must not have a trailing slash

`https://portal.example.com/callback` — not `.../callback/`. A mismatch fails
at the IdP with:

```
AADSTS50011: The redirect URI specified in the request does not match …
```

This happens **before your application code runs**, so there is nothing to
debug in the app. If sign-in dies at the Microsoft page rather than coming back
to your callback, check for a stray slash first — the app registration and the
MSAL config must agree byte for byte.

## Contact resolution — by email, not by object id

The API matches the caller to a Dataverse row by comparing the **lowercased
email claim** against `contact.emailaddress1`.

It is **not** `oid` and **not** `sub`. Those are stable identifiers and would be
the obvious choice, but the contacts already exist in Dataverse with no Entra
identifier on them, so email is the join.

A scope can still **record** the identifier (API 1.64.0+): a portal event can
write `{externalId}` (`oid`, else `sub`) to a table or column on each visit,
for officers to find the person's account in the identity provider. Sign-in
still matches on email. See `events.md`.

The claim is taken in this order, first match wins:

| Order | Claim | Condition |
|---|---|---|
| 1 | whatever `{SCOPE}__OIDC_EMAIL_CLAIM` names | if configured for that scope on the deployment |
| 2 | `email` | |
| 3 | `preferred_username` | **only if it contains `@`** — CIAM sometimes puts a non-email username here |
| 4 | `emails[]` | first entry |

The result is lowercased before the comparison, so case in either the token or
the contact record is irrelevant. A token carrying none of these is a 401:

```
Token does not contain an email claim. Ensure the identity provider includes
the email in access tokens.
```

That is a claims-mapping problem in the app registration, not an API problem.

**Whatever that claim says, the API believes.** It verifies the token's
signature, issuer, audience and expiry, and nothing else — no check that the
address was ever verified. So the identity provider must only put verified
addresses in the claim. Entra External ID's email sign-up verifies them; a
federated or custom provider may not, and a workforce tenant lets its admins
set a user's email to anything. That goes for every claim in the order above,
not just the configured one: point `{SCOPE}__OIDC_EMAIL_CLAIM` only at a claim
the provider has verified and the user cannot edit, and make sure the fallbacks
are too.

### The consequence: a valid token with no contact

If no contact matches, the token still authenticates. You get a session, a
`sub`, and a resolved permission list — and then:

| Route | Result |
|---|---|
| `/{scope}/me/...` | **404** `No Dataverse contact found for <email>` |
| `/{scope}/team/...` | **404** — same |
| `/{scope}/all/...` | works — `all` applies no join, so it tolerates a missing contact |
| `/{scope}/me/whoami` | **200**, with `dataverseContact: null` |

The message ends with the email the token carried, so **match on the prefix**,
not on the whole string. A second wording, `No Dataverse contact found for your
account.`, comes from the same failure reached down other paths (a lake-backed
`/me` route, the MCP tools) — a client checking for either should check for
`No Dataverse contact found`.

`POST /me/{table}` is no different: contact resolution runs first and 404s
there too. The handler does carry a `401 Could not resolve contact for
authenticated user` behind it, but nothing reaches it.

This is the failure that looks most like a bug and is least like one. The user
signed in successfully, so the client shows them as logged in, and then every
page is empty or 404. `whoami` names the cause in one call.

Common causes: the contact's `emailaddress1` differs from the sign-in address
(a work alias, a changed surname, a typo), or the contact simply has not been
created yet. Self-registration, where a scope enables it, exists to close that
gap — see `sdk.md` for `me.register()`.

### More than one match, and inactive matches

The lookup returns every **active** contact whose `emailaddress1` matches,
oldest first. In the default parent-account model several matches become a
choice of company (below), with the oldest as the default; in the
associated-accounts model only the oldest is used.

Deactivating a contact stops it matching (API 1.24.0 and later; older
deployments match inactive contacts too). Deactivate one of several and that
company's access ends. Once every contact an email had is inactive, the API
refuses the person on every data route with a 403 ("Your access was withdrawn
by an administrator"), and they can't sign themselves up again; whoami still
answers, so a portal can say why. A brand-new person with no contact at all is
unaffected. Contact matches are cached for five minutes, so allow that long.

### Contacts a scope doesn't let in (contact filters)

A scope can narrow which contacts count with `contactFilters` in its
defaults (Terraform `contact_filters`, API 1.27.0 and later): OData conditions
a contact must also meet, e.g. `cpa_portaluser eq true`. A contact that has the
email but fails them is **not enabled**, which is different from having no
contact:

| Call | Answer |
|---|---|
| `/me`, `/team`, `/all`, MCP, private choices | **403**, `code: "contact_not_enabled"`, "Your account isn't set up for online access. Contact us to have it turned on." |
| `POST /me/register` | the same 403 — it won't create a second contact to get round the filters |
| `GET /me/claimable-companies` | leaves out a company whose contact for the email is filtered out |
| `/me/whoami` | **200**, with that contact not resolved |

A person with no contact at all can still register where the scope allows it,
but the new contact meets the filters only if something sets the column, so
until then they get the same 403. The deactivation 403 carries
`code: "access_withdrawn"`. Match on `code`, not the message.

Because the address is the join, API 1.24.0 and later refuse any update that
changes a contact's `emailaddress1`, whatever the route declares. Mark it
read-only on every route that exposes contacts anyway, so a client never offers
an edit that fails — see `security.md`.

## Checking a token

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v2/$SCOPE/me/whoami" | jq
```

The full response shape is in `routes.md`. `whoami` is deliberately tolerant —
it is a diagnostic, so it answers 200 wherever it possibly can:

| Result | Means |
|---|---|
| `401 Missing or malformed Authorization header` | No `Bearer` token reached the API |
| `401 Token has expired` / `Invalid token` / `Token validation failed: …` | The token itself is wrong — audience, issuer, signature, or expiry |
| `200` with `dataverseContact: null` | The token is fine; no contact matched the email |
| `200` with a contact | Auth is not your problem. Read `identity.permissions` next |

A 401 and a 200-with-null are entirely different fixes: one is app registration,
the other is data.

## Multiple companies

A contact can be associated with more than one company; `hasMultipleCompanies`
tells you whether the UI needs a company switcher. The active company changes
what `team` returns, and is selected with the `X-Company-Id` request header. In
the SDK this is `withCompany()` — see `sdk.md`.

The header chooses among companies the caller already has; it is not a way to
act as anyone else. The API compares it with the companies resolved from the
token's email, and refuses a value that isn't one of them — on `me`, `team` and
writes, a 403 `Selected company does not belong to your account.` (or
`Selected contact …` in the parent-account model).

When `team` cannot work out which company applies, the 404 says so explicitly:

```
No company account is available for team access. In the parent-account model
your contact must belong to an account (parentcustomerid); in the
associated-accounts model you must select a linked company (X-Company-Id).
```

That message names both models and tells you which input is missing — read it
rather than assuming the permission is wrong.

## The public tier needs no token at all

`GET /{scope}/public/{table}` is unauthenticated, available only for tables
published with `publicRead: true`. Use it for genuinely open reference data —
service catalogues, opening times. Never reach for it to sidestep an auth
problem: it exposes those rows to the entire internet.

It is read-only apart from one opt-in. A table that also sets
`publicCreate: true` accepts an unauthenticated `POST /{scope}/public/{table}`,
with no token, no contact resolution and no permission check — an anonymous
enquiry form, in effect. Anyone on the internet can then insert rows into that
table, so it is a decision to make per table and defend, not a default. Every
other `public` write is a 405.

Custom APIs are the same: `/{scope}/public/actions/{name}` is anonymous only for
an API published on the `public` tier. Others answer on `me`, `team` or `all`
with a token — see `routes.md`.
