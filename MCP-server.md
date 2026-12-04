# MCP server

Vulnizard gives its data to AI assistants through the [Model Context Protocol](https://modelcontextprotocol.io). The same tools are served over HTTP, where the assistant acts as a user, and locally over stdio, with full access.

Everything is read-only until an administrator allows writing.

## Connect over HTTP

Over HTTP, the assistant authenticates with the API token of a user and acts as that user. It only sees the organizations of that user and has the role of that user.

1. As an administrator, turn on the MCP endpoint in *Admin → MCP*.
2. Create an API token in *Settings* (your account).
3. Add the server to the assistant.

   ```bash
   claude mcp add --transport http vulnizard https://vulnizard.example.org/mcp \
     --header "Authorization: Bearer <api token>"
   ```

## Connect over stdio

Over stdio, the server runs on the machine that holds the database, without the web server and with full access to every project.

```bash
claude mcp add vulnizard -- /path/to/vulnizard --db /path/to/vulnizard.db mcp
```

There is no account over stdio. The audit records what is changed this way under the name `mcp-stdio`. Over HTTP, it records changes under the account of the token.

## Allow writing

Write tools are off by default.

- Over HTTP: an administrator allows them in *Admin → MCP*. The same page shows the list of tools.
- Over stdio: start the server with `--allow-write`.

The audit history records the decisions made through MCP under the name of the user.

## Read tools

`search_cves`, `get_cve`, `list_vendors`, `list_products`, `list_weaknesses`, `list_projects`, `list_reports`, `get_report`, `list_applications`, `list_watchlist`, `get_evolution`, `get_summary`, `get_state_at`, `get_audit_log`, `list_inventory`, `list_machines`, `list_notifications`, `get_security_log`, `database_status`.

- `get_security_log` is for administrators. Each entry has a `level`, and the argument `level` narrows to that level and above. See [Logs and exports](Logs-and-exports#levels).
- `list_machines` exists from version 0.3.11. See [Machine tools](#machine-tools).
- In `list_applications`, `source` is `manual` for an application added by hand and `inventory` for one brought by an inventory source.
- `get_cve` gives the whole description of a CVE.
- [Tool details](#tool-details) covers `get_summary`, `get_evolution`, `list_watchlist`, `get_state_at`, `get_audit_log`, `list_notifications` and `database_status`.

## Write tools

`create_project`, `subscribe`, `unsubscribe`, `add_application`, `update_application_version`, `choose_components`, `delete_inventory_source`, `request_sync`, `set_cve_status`, `approve_machine`, `refuse_machine`, `revoke_machine`.

- `choose_components` monitors or ignores discovered components of an inventory source.
- `delete_inventory_source` (from version 0.3.11) deletes a source by its name. What only it reported stops being tracked, and a machine that fed it waits for approval again.
- `request_sync` is for administrators, over HTTP only.
- `set_cve_status` closes, accepts a risk with a justification, or marks not applicable. `until` gives the last day an acceptance holds, after which the entry goes back to review.
- `approve_machine`, `refuse_machine` and `revoke_machine` exist from version 0.3.11. See [Machine tools](#machine-tools).

`set_cve_status` refuses `treated` for an application reported by a collector: its entry closes when the reported version is no longer affected.

An archived project is read, never written.

## Machine tools

> From version 0.3.11.

The four tools belong to the inventory (beta) and need the permission to manage machines: owner, editor, or a composed role that has it.

| Tool | Access | Effect |
|---|---|---|
| `list_machines` | Read | Gives the machines of an organization (waiting, approved, revoked) with the fingerprint of their key. `asked_project` is the project their enrollment token was made for, when it names one. |
| `approve_machine` | Write | Puts a waiting machine into a project. |
| `refuse_machine` | Write | Removes the request of a waiting machine. |
| `revoke_machine` | Write | Refuses an approved machine for good. |

`approve_machine` takes the fingerprint the machine printed and approves nothing when it is not the one Vulnizard holds. Approving is vouching for that key.

Enrollment tokens are created in the web interface only. See [Machines](Machines).

## Tool details

### `get_summary`

`get_summary` gives the figures of the *Overview* and nothing else: no CVE, no application, no name. The REST API answers the same at `/api/summary`.

| Arguments | Scope |
|---|---|
| `org` and `project` | One project |
| None | Every project the caller holds a role on |
| `org` alone | The projects of one organization. An organization the caller holds nothing in gives figures of nothing. |

As of today:

- `open`: the entries to review.
- `overdue`: the entries past their remediation deadline.
- Each has a `total` and a count per severity: `critical`, `high`, `medium`, `low`, and `none` for CVEs without a score. The severity is the one the CVE has today.
- `overdue_days`: `avg` and `max` days past the deadline.

Over the last `period_days` days (argument `days`, 1 to 365, 90 by default):

- `resolved`: the entries decided then (closed, not applicable or risk accepted) whose decision still stands.
- `resolved_avg_days`: the average number of days from their detection to that decision.

An average over nothing is `null`, never 0.

### Executive accounts

An account that only holds the executive role is offered `get_summary` and `list_projects` and no other tool. `list_projects` gives the names of its projects, marked `summary_only`. The rest is neither listed nor callable.

Where an account is executive of one project and reads others, `list_projects` marks the former `summary_only`, and every other tool treats that project as unknown. See [Roles and permissions](Roles-and-permissions#executive-role).

### `get_evolution`

`get_evolution` gives one object per day. `open_by_severity` splits its `open` (the entries to review at the end of the day) into five counts, in this order: critical, high, medium, low, no score. The severity is the one each CVE has today.

### `list_watchlist`

`list_watchlist` answers one page at a time: `{ total, offset, limit, entries }`.

- The default is 50 entries and the maximum 500. A `limit` outside 1 to 500 is refused.
- Pass `offset` for the next page.
- The `application` filter matches the name whatever its case.
- `overdue: true` keeps the entries to review that are past their deadline, most overdue first.

By default, an entry is one short line: `cve_id`, `application`, `version`, `org`, `project`, `status`, `cvss`, `kev`, `detected`, and its deadline. `detail: full` gives every field, with the CVE description cut after 200 characters.

The short form leaves out a field that does not apply:

- no `kev` or `version_unknown` means false;
- no `cvss`, `due_at`, `days_left`, `overdue_days`, `resolved_in_days` or `accepted_until` means there is none.

Deadline fields:

- An entry to review carries `due_at` (a day, UTC), `days_left` (negative once overdue) and `overdue_days`.
- A decided entry carries `resolved_in_days`, from its detection to the decision.
- An entry carries `accepted_until` when its acceptance has an end.

The delays are those of the organization of each project. See [Remediation deadlines](Remediation-deadlines).

### `get_state_at`

`get_state_at` answers one page with the `total`, like `list_watchlist`. It gives `due_at` and `overdue_days`, as of that day, for the entries that were to review then.

### `get_audit_log`

`get_audit_log` answers one page at a time: `{ total, offset, limit, events }`. The default is 100 events and the maximum 500. Pass `offset` for the next page.

- By default it lists every decision.
- `decision: accepted` keeps the accepted risks only.
- `event: detected`, `removed` or `all` adds the entries a scan brought in and those that left with their application.

### `list_notifications`

`list_notifications` gives the destinations of the project with what each sends: `destination`, `kind`, `scope` (`project`), `events`, `min_cvss`, `enabled`. No event means the destination sends nothing.

Instance administrators and the local operator also get the destinations of the organization and of the instance (`scope` `organization` or `instance`). These receive the notifications of the project too.

The tool never returns the target of a destination (address, URL, topic).

### `database_status`

`database_status` gives:

- the version of the software;
- the `commit` it was built from (from version 0.3.11);
- its `channel`, when it is a build made before a release (`staging`) (from version 0.3.11);
- the version of the database schema;
- under `beta`, the features that were not tried against the real thing yet, each with a `report` link that opens a filled GitHub issue.

## Organizations that require two-step sign-in

An organization that [requires two-step sign-in](Accounts-and-sign-in#require-two-step-sign-in) stays closed, through MCP too, to a member without a second factor.
