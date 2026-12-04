# Web interface

`vulnizard serve` serves the web interface at `http://127.0.0.1:8000` by default. The navigation has two visibly separate sides: *My products*, what you run and follow, and the *CVE database*, reference information.

![A tour of the interface on demonstration data: Overview, Vulnerabilities, Overdue, Applications, History, Audit and Projects](https://raw.githubusercontent.com/likarum/Vulnizard/main/docs/tour.gif)

## Header

The actions of the header are icons: day or night colors, administration, your account, log out.

When the window is too narrow for the views to hold on one line, they fold with the CVE database behind the three-line button. The button unrolls them as a menu over the page.

A warning sign beside *Vulnizard* reports a [defect of the instance](Administration#defects-of-the-instance).

## My products

A [project selector](Projects-and-organizations#project-selector) filters every view of *My products*.

| View | Content | Details |
|---|---|---|
| *Overview* | The executive figures, and nothing else | [Overview](#overview) |
| *Vulnerabilities* | The CVEs affecting the deployed versions, and the decisions | [Applications and triage](Applications-and-triage#vulnerabilities-view) |
| *Overdue* | What is late and where | [Overdue](#overdue) |
| *Applications* | What you run and in which version, and the inventory sources | [Applications and triage](Applications-and-triage#applications-view) |
| *Machines* | The machines that enrolled with the collector. From version 0.3.11 | [Machines](Machines) |
| *Subscriptions* | Vendors or products whose every CVE change you follow | [Subscriptions](#subscriptions) |
| *History* | The evolution over time and the state at any past date | [History](#history) |
| *Audit* | Who decided what, when and why | [Audit](#audit) |
| *Settings* | Per project: notification destinations and members | [Projects and organizations](Projects-and-organizations#project-settings) |

The *Machines* view is beta and shows while the inventory is open. It lists the machines waiting for approval, those that deliver, the enrollment tokens and how to enroll a machine.

### Overview

The Overview gives figures only. Each count leads to the list of what it counts.

| Figure | Definition |
|---|---|
| Open | Vulnerabilities still to review, in total and by severity (critical, high, medium, low, no score). One CVE on one application counts for one. |
| Overdue | The open ones past their [remediation deadline](Remediation-deadlines), in total and by severity. |
| Average lateness | Average of the overdue ones, in days past the deadline. |
| Worst | The most overdue one, in days past the deadline. |
| Average time to resolve | In total and by severity, from the detection to the decision. |

- *Resolved* means decided: closed, not applicable or risk accepted.
- The average covers the decisions taken during the last 90 days (30, 90 or 365 on request) that still stand. A decision reopened since does not count. A decision taken before its application was removed does.
- The severity is the one the CVE has today.
- A figure with nothing to measure shows a dash, never a zero.

The same figures are drawn above the table: open by severity, in time or overdue, average time to resolve, resolutions of the period.

The Overview also says when the database was last synchronized. Administrators start a sync from *Admin → Vulnerability sources*.

### Overdue

By application, the view gives how many overdue vulnerabilities, their average and worst lateness, the worst first. Each row leads to the overdue entries of that application, in its project.

Over time, the view draws three charts:

- today's overdue vulnerabilities by week of detection: a batch that arrived at once is one tall week;
- today's overdue vulnerabilities by week of deadline;
- how many were overdue at the end of each day of the last 30, 90 or 365 days, entries removed since included: a period without triage is a line that keeps climbing.

Each chart has its figures in a table under it.

### Subscriptions

A subscription follows every CVE change of a vendor or a product, without a version. The changes go into the daily reports and the notifications.

An application, with its version, feeds the list of vulnerabilities instead. See [Applications and triage](Applications-and-triage).

Add a subscription with the **+** button at the top of the view. With all projects shown, the form asks for the project, among those you may manage.

### History

Over 30, 90 or 365 days, the view draws:

- the CVEs to review at the end of each day, stacked by severity (critical, high, medium, low, no score);
- the accepted risks, as a line of their own;
- the figures of both in a table under them;
- the daily activity: new, accepted, closed.

The severity is the one each CVE has today, which may differ from the one it had that day.

The view then gives the state of every tracked CVE at any past date. Click a day in a chart, or pick it in the date field. A past state is marked as such, with a link back to today.

The state of the day shown is also drawn:

- with all projects: to review by project and by severity (each project its own color), and every tracked CVE by project and status;
- for a single project: by severity, by status and by application.

### Audit

The view lists who decided what, when and why, accepted risks first. The audit is a chained log: see [Logs and exports](Logs-and-exports#audit-of-decisions).

## CVE database

The reference side holds:

- the CVEs, with their change history. Search by keyword, CVE-ID, vendor, product, CVSS, CWE, KEV and personal tags;
- vendors and products;
- weaknesses.

## Lists, charts and JavaScript

- Every list can be sorted: click a column header, click again to reverse.
- Every list can be filtered with its search box.
- Charts are SVG rendered by the server. The charts over time come with their figures in a table.
- The JavaScript shipped is a handful of small same-origin files: passkeys, filters that apply while typing, and the color theme.
- Everything works without JavaScript except passkeys and the choice of a theme.

## Color themes

*Settings* (your account) has a menu of color themes: Classic, Forest, Plum, Sand, Dracula, Nord, Noctis and High contrast. The header has a day or night button (a moon or a sun).

- The browser keeps the choice, not the account: another browser starts from the default.
- Until the button is used, day or night follows the system setting, and keeps following it.
- Without JavaScript, the page is Classic and follows the system setting too.
- Severity badges and marks keep the same colors in every theme.

## Account settings

*Settings* (your account) holds the password, the passkeys and two-step sign-in, the API tokens, the invitations and the color theme. See [Accounts and sign-in](Accounts-and-sign-in) and [REST API](REST-API#authentication).

## Beta features

A feature carries a **beta** badge when it passed its tests but was not yet tried against the real thing: a real identity provider, a real mail server, months of use.

The badge is a link. It opens a new issue on GitHub, already filled with the feature and the version. Nothing of the instance is put in it.

`GET /api/beta` and the `beta` field of the MCP tool `database_status` give the same list, with the same link. [What has been tested](What-has-been-tested) says how far each feature was verified.
