# Portal events: what the API writes when people sign in

Contact API 1.64.0+. Some things happen to a person that only the API sees:
they sign in for the first time, they come back, they register, they join a
company, they're turned away. Dataverse never hears about them unless something
writes them down. **Portal events** are the scope's configuration for that: the
`events` object in its `defaults.json` (Terraform: `events_json = jsonencode({…})`
on `dataversecontact_permissions_sync`). No code runs from it, and a portal
doesn't call anything: the API writes on its own, after the response.

Writes **through** the API (a case created, a contact updated) aren't events.
Dataverse already sees those, so a flow or plugin on that table reacts to them.

## The events

| Event | When it fires |
|---|---|
| `firstSignIn` | A contact's first signed-in request to the scope (REST, MCP or `whoami`), while the contact's date column (`since`, else the first `setColumns` column written with `"{now}"`) is empty |
| `visit` | A request when the last visit is more than `atMostEvery` old (default `"8h"`) |
| `registered` | `POST /me/register` created the contact, once per contact made |
| `joinedCompany` | `register` created the contact under a company (a domain join), once per company |
| `signInRefused` | A known contact turned away with `access_withdrawn` or `contact_not_enabled`, at most once per `atMostEvery` (default `"1h"`) |

The API never sees a sign-in, only requests carrying a token, and tokens renew
themselves about hourly. So a visit is "a request, when the last one recorded is
more than `atMostEvery` old", not a login. Someone working in the portal all day
gets a visit in the morning and another one window later. A caller with no
contact (a stranger on `/all`) fires nothing: there's nothing to write to.

## What each event can do

```jsonc
"events": {
  "firstSignIn": { "setColumns": { "new_portaluser": true, "new_portalfirstsignin": "{now}" } },
  "visit": {
    "atMostEvery": "8h",
    "upsertRow": {
      "table": "new_portalidentity",
      "key": ["new_externalid", "new_contact"],
      "columns": { "new_externalid": "{externalId}", "new_contact": "{contact}", "new_lastseen": "{now}" },
      "onCreate": { "new_firstseen": "{now}" }
    }
  },
  "signInRefused": {
    "createRow": { "table": "new_portalsignin", "columns": { "new_contact": "{contact}", "new_reason": "{reason}" } }
  }
}
```

| Action | Writes |
|---|---|
| `setColumns` | Columns on the person's contact (the one acted as, with one contact per company) |
| `setAccountColumns` | Columns on the company acted for, when there is one |
| `createRow` | `{ table, columns }`: a new row every time (a log) |
| `upsertRow` | `{ table, key, columns, onCreate }`: the row with that key updated, or created with `onCreate` too. No alternate key needed: rows the API creates get an id worked out from the key, so two servers can't make two |

Values are literals (`true`, `"Refused"`, `3`, `null`) or the event's own:
`"{now}"`, `"{contact}"`, `"{account}"` (left out when there's no company),
`"{email}"`, `"{externalId}"` (the token's `oid`, else `sub`), `"{issuer}"`,
`"{scope}"`, `"{channel}"` (`portal`, `agent`, `mcp-key`), `"{event}"`,
`"{reason}"` (`signInRefused` only), `"{correlationId}"`. A lookup is written
by naming `"{contact}"` or `"{account}"`; a choice by its number or label. An
MCP API key minted from 1.64.0 on remembers the sign-in it was minted from, so
`{externalId}` and `{issuer}` are that sign-in's, and an agent using the key is
recorded as the same person. An older key gives its own subject with issuer
`mcp-key`, which says plainly it is the key's identity.

## What it won't do

Saving the defaults checks every table and column against the scope's
Dataverse, and refuses (a `400`, `code: "events_invalid"`):

- a table or column that doesn't exist, can't be set, or doesn't take the value;
- anything that decides who signs in: the contact's sign-in column, a column the
  scope's `contactFilters` read, `parentcustomerid`, the account's join domain
  column, and rows in contact, account or the API's `cpa_` tables.

So an event can't switch someone on for `contactFilters`, move them to another
company, or grant them a permission. And it holds no logic: "email the account
manager when someone joins" is a row written by `joinedCompany` and a flow on
that table.

## When something didn't get written

Events run after the response and never fail a request, so a portal sees
nothing. Look in the deployment's Application Insights:

| Event | Means |
|---|---|
| `PortalEventFired` | It fired: which event, actions and how many failed |
| `PortalEventFailed` | A write failed: `stage` is the action (or `since` for the date-column read), `error` a status and Dataverse code. Usually a missing privilege for the API's application user, or a column deleted since the save |
| `PortalEventSkipped` | An action needed a value the request didn't have, such as `{externalId}` from a token that names nobody |

No `PortalEventFired` at all: check the scope has `events` (`GET
/api/v2/_admin/{scope}/table-manager/defaults`), that the caller has a contact
(`whoami`), and, for `firstSignIn`, that the contact's date column is still
empty. Every write is also in the audit, with tier `event` and route
`event:<name>`.
