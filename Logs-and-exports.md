# Logs and exports

Vulnizard keeps two chained logs: the security log (one chain for the instance) and the audit of decisions (one chain per organization). Entries cannot be changed or removed without breaking the chain. Both logs export as signed files that anyone can verify offline.

## Verify an export

1. Export the log as signed JSON, from its page or from the API (`/api/security-log`, `/api/organizations/{org}/audit`).
2. Read the key fingerprint on the page of the log.
3. Run the check with that fingerprint.

   ```bash
   vulnizard log verify vulnizard-security-log-2026-11-21.json --key 9960a4d6b9b1ce90
   ```

The command ends with status 0 when the export is verified, 1 when it is not.

The check fails if a field was changed, an entry removed or inserted, the order changed, or if another key signed.

`--key` is required. An export carries its own key, so a file consistent with itself proves nothing about who signed it.

## Export formats

| Format | Content | Use |
|---|---|---|
| Signed JSON | Every entry, the last hash and a signature by a key of the instance | Verification with `vulnizard log verify` |
| CSV | The entries | Reading |

## Limits of the proof

A verified export is what the instance signed, and nothing was altered in between.

The signature does not protect against whoever controls the server. They hold the signing key and could rewrite a log and sign it again.

The defence is to keep exports elsewhere, or to have them fetched regularly through the API. A later export must begin with the same entries and the same hashes, so a rewrite shows as soon as two exports disagree.

## Chaining

Each entry stores a hash of its content and of the previous entry. Changing, removing or reordering an entry breaks the chain from there on.

The pages say whether the chain is intact: *Admin → Security log* for the security log, and the page of an organization for its audit.

## Audit of decisions

The audit records who decided what, when and why, for the CVEs of an organization. The *Audit* view shows it. See [Web interface](Web-interface#audit).

- The audit is append-only.
- It survives the deletion of a project.
- Deleting the whole organization deletes its audit.
- Decisions made through MCP over HTTP are recorded under the name of the user. Changes made over stdio are recorded under the name `mcp-stdio`.

## Security log

Administrators read the security log in *Admin → Security log*. Each account reads its own events on its own page.

### Levels

Each line has a level, which comes from the kind of event.

| Level | Events |
|---|---|
| *error* | A defect of the instance |
| *warning* | What weakens an account or was refused: a second factor reset, a recovery code used, an account suspended, an administrator right given, a closing by hand refused |
| *info* | The rest |
| *debug* | Exists, and nothing uses it yet |

Vulnizard stores nothing with the line for the level. Older lines have a level too, the chain is unchanged, and the signed export does not carry the level.

The page and the MCP tool `get_security_log` narrow to a level and above, and to one kind of event. The kind is the name each line stores: `defect_found`, `close_refused`, `right_changed` and others. The two filters combine.

### Events recorded

An entry says who did it, about whom, and what changed. A key, a secret or a token is never written there.

Sign-in factors:

- a factor set up or removed;
- recovery codes generated or used;
- a lock after too many wrong answers;
- a reset;
- a change of the two-step requirement;
- a password replaced through the reset link.

Invitations: sent, accepted, declined, cancelled.

Acts of administration:

- accounts created, in the interface and on the server;
- the administrator right given or removed;
- roles given, changed or removed at the instance, on an organization or on a project;
- roles composed or removed;
- organizations and projects created or deleted, projects archived or unarchived;
- sign-on providers saved, disabled or deleted;
- provisioning tokens and the roles of provisioned groups;
- API tokens created or removed;
- password resets;
- accounts suspended for not being used;
- the settings of the instance: sources, synchronization interval, NVD key set or removed, MCP, limits, deadlines, passwords refused.

Other events:

- the defects of the instance, when they appear and when they are over;
- a *Close* asked for an application reported by a collector, which is refused;
- the changes of remediation deadlines, of the instance or of an organization;
- the deliveries of a machine that are refused (from version 0.3.11).
