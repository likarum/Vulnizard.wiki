# REST API

Vulnizard serves a read-only REST API under `/api`. It gives the CVE database, the projects with their tracked CVEs and reports, the figures of the Overview and the signed log exports.

## Authentication

Send an API token, or HTTP Basic credentials.

```bash
curl -H "Authorization: Bearer <token>" https://vulnizard.example.org/api/summary
```

- Create tokens in *Settings* (your account). Creating one asks for the password again.
- API tokens are not asked for a second step.
- HTTP Basic with a password is refused once a second factor is set or required by the instance.
- When the instance [refuses passwords](Single-sign-on-and-provisioning#refuse-passwords-on-the-whole-instance), the API takes tokens only.
- Changing or resetting a password revokes the API tokens of the account.

## Endpoints

| Endpoint | Content |
|---|---|
| `/api/cve` | CVEs |
| `/api/cve/{id}` | One CVE |
| `/api/vendors` | Vendors |
| `/api/vendors/{vendor}/products` | Products of a vendor |
| `/api/weaknesses` | Weaknesses |
| `/api/organizations` | Organizations |
| `/api/organizations/{org}/projects` | Projects of an organization |
| `/api/organizations/{org}/projects/{project}` | One project |
| `/api/organizations/{org}/projects/{project}/reports` | Reports of a project |
| `/api/organizations/{org}/projects/{project}/reports/{day}` | Report of a day |
| `/api/organizations/{org}/projects/{project}/watchlist` | [Tracked CVEs of a project](#tracked-cves-of-a-project) |
| `/api/summary` | [Figures of the Overview](#summary-figures), for every project the account holds a role on |
| `/api/organizations/{org}/projects/{project}/summary` | Figures of the Overview, for one project |
| `/api/summary/projects` | The projects those figures go with (`org`, `project`, `role`) |
| `/api/organizations/{org}/audit` | Signed export of the audit of decisions. See [Logs and exports](Logs-and-exports). |
| `/api/security-log` | Signed export of the security log. See [Logs and exports](Logs-and-exports). |
| `GET /api/beta` | The [beta features](Web-interface#beta-features), each with its issue link |
| `POST /api/inventory` | Delivery of an inventory, with the token of an [inventory source](Inventory-sources#kinds-of-source). |

In a project, `role` carries the name of a built-in role, or the text of what a composed role adds up to, such as `custom (view, triage)`.

## Tracked CVEs of a project

`/api/organizations/{org}/projects/{project}/watchlist` answers 200 entries per page.

| Parameter | Usage |
|---|---|
| `?status=untreated\|accepted\|treated\|not_applicable` | Keeps the entries of one status. |
| `?overdue=1` | Keeps the entries to review past their deadline, most overdue first. |
| `?page=` | Chooses the page. |

Fields about the [remediation deadline](Remediation-deadlines):

- An entry to review carries `due_at` (a day, UTC), `days_left` (negative once overdue) and `overdue_days`.
- A decided entry carries `resolved_in_days`, from its detection to the decision.

## Summary figures

The summary endpoints give the figures of the *Overview*: figures only, no CVE and no name.

```
{ as_of, open, overdue, overdue_days: { avg, max }, period_days, resolved, resolved_avg_days }
```

- `open`, `overdue`, `resolved` and `resolved_avg_days` each hold `total`, `critical`, `high`, `medium`, `low` and `none` (no score).
- An average over nothing is `null`.
- `?days=` sets the period of the resolution figures, 1 to 365, 90 by default.
- `?org=` on `/api/summary` keeps the projects of one organization.
- `/api/summary` counts every project the account holds a role on, executive included.

[Web interface](Web-interface#overview) defines each figure.

## Accounts confined to the Overview

An account [confined to the Overview](Roles-and-permissions#accounts-confined-to-the-overview) gets the three summary endpoints. Every other endpoint answers 403.

## Organizations that require two-step sign-in

An organization that [requires two-step sign-in](Accounts-and-sign-in#require-two-step-sign-in) stays closed, through the API too, to a member without a second factor.
