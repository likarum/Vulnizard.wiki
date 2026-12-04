# Administration

Administrators manage the instance from the *Admin* menu. Settings saved there override the configuration file and apply without restart.

## Admin menu

| Page | What it manages | Details |
|---|---|---|
| *Vulnerability sources* | The sources that are enabled, their last run, a sync on demand, the sync interval and the NVD API key | [Vulnerability sources](Vulnerability-sources) |
| *Notifications* | The destinations of every project, organization and of the instance, and whether targets may be on a private network | [Notifications](Notifications#admin-page) |
| *Deadlines* | The remediation delays per severity and for exploited CVEs | [Remediation deadlines](Remediation-deadlines) |
| *MCP* | The MCP endpoint of the server, whether assistants may modify data, and the list of tools | [MCP server](MCP-server) |
| *Users* | Accounts, their rights, the two-step requirement and the suspension of unused accounts | [Accounts and sign-in](Accounts-and-sign-in) |
| *Roles* | The composed roles of the instance | [Roles and permissions](Roles-and-permissions#composed-roles) |
| *Single sign-on* | Sign-on providers, provisioning tokens and the refusal of passwords | [Single sign-on and provisioning](Single-sign-on-and-provisioning) |
| *Security log* | The chained log of security events and acts of administration | [Logs and exports](Logs-and-exports) |
| *Status* | The defects of the instance | [Defects of the instance](#defects-of-the-instance) |

Every change of a setting of the instance is written to the [security log](Logs-and-exports#events-recorded) with its author.

## Defects of the instance

A warning sign beside *Vulnizard*, at the top of every page, says that something is failing. Every signed-in account sees the sign. Only administrators are told what is wrong: for them the sign leads to *Admin → Status*, which lists the defects.

The defects are:

- no synchronization completed for more than 24 hours, or none ever;
- a source whose last synchronization failed;
- a notification destination that failed three times in a row, until it answers again;
- an approved [machine](Machines) that delivered nothing for `[inventory] machine_silent_days` days, 7 by default (from version 0.3.11).

Vulnizard writes each defect in the security log when it appears (level *error*) and when it is over (level *info*), within about twenty seconds.

## Server-side recovery

Some actions need a shell on the server, because the web interface cannot do them or is no longer reachable.

| Situation | Command |
|---|---|
| The only administrator lost the password | `vulnizard user passwd <name>` |
| The sign-on provider is lost and passwords are refused | `vulnizard user password-sign-in on` |
| An administrator lost every second factor | `vulnizard user reset-mfa <name>` |
| The key file must be backed up | `vulnizard key export` |

[Command line](Command-line#accounts) lists every account command.
