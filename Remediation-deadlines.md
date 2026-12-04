# Remediation deadlines

Each entry to review is due a number of days after its detection. The delay depends on the severity its CVE has today. Administrators set the delays for the instance, and the owners of an organization may replace them for its projects.

## Default delays

| Case | Delay in days |
|---|---|
| Critical | 7 |
| High | 30 |
| Medium | 90 |
| Low | 180 |
| CVE without a score | The medium delay |
| CVE known to be exploited (CISA KEV) | 14, when it is shorter than the delay of the severity |

Each delay is a whole number of days from 1 to 3650.

## Set the delays of the instance

1. Open *Admin → Deadlines*.
2. Change the delay per severity, or the delay of the exploited CVEs.
3. Save.

## Replace the delays for an organization

The owners of an organization do this.

1. Open the page of the organization, section *Remediation deadlines*.
2. Fill in the delays to replace. A field left empty follows the instance, and keeps following it when the instance changes.
3. Save.

With all projects shown, each entry follows the delays of its organization.

## How a deadline is computed

Vulnizard computes deadlines when they are read, from the severity the CVE has then. Changing a delay applies at once to every entry still to review.

- Any decision stops the clock: a decided entry is never overdue.
- A reopened entry is due at its first deadline again.
- Changing the version of the application moves nothing.

The security log records every change of a delay, of the instance or of an organization, with its author.

## Where deadlines show

- The *Due* column of the [Vulnerabilities view](Applications-and-triage#due-column).
- The [Overview and Overdue views](Web-interface).
- The daily [deadline digest](Notifications#deadline-digest).
- The fields `due_at`, `days_left` and `overdue_days` of the [REST API](REST-API#tracked-cves-of-a-project) and of the [MCP server](MCP-server#list_watchlist).
