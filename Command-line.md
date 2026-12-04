# Command line

The `vulnizard` binary synchronizes, searches and prints CVEs without the web server, and holds the server-side commands for accounts, keys and logs. [Installation](Installation#start-from-source) explains how to build it.

## Synchronize CVE data

```bash
vulnizard sync
```

The command synchronizes the enabled sources. The first run reads the whole history of the NVD, about half an hour without an API key. Later runs read what changed.

| Option | Usage |
|---|---|
| `--full` | Forces a full sync instead of an incremental one: reads the NVD again from the start. |
| `--months <n>` | How far back the NVD is read, in months. `0` reads the whole history. The default is the configuration. Example: `vulnizard sync --full --months 24`. |
| `--source <source>` | Synchronizes one source only: `nvd`, `cisa_kev`, `epss`, `exploitdb`, `metasploit`, `nuclei`, `osv`, `vulnrichment`, `distros`. |

[Vulnerability sources](Vulnerability-sources) describes each source.

## Search CVEs

```bash
vulnizard search                 # all CVEs, the most recent first
vulnizard search "apache"        # by keyword
vulnizard search --kev --min-cvss 8.0 --limit 50
```

The optional argument is the search text: a CVE ID, a keyword, a vendor or a product.

| Option | Usage |
|---|---|
| `--min-cvss <score>` | Keeps the CVEs with at least this CVSS score, for example `9.0`. |
| `--min-epss <score>` | Keeps the CVEs with at least this EPSS score, for example `0.5`. |
| `--kev` | Keeps the Known Exploited Vulnerabilities only. |
| `--has-exploit` | Keeps the CVEs with public exploits only. |
| `--vendor <vendor>` | Keeps the CVEs of a vendor, for example `microsoft`. |
| `--product <product>` | Keeps the CVEs of a product. |
| `--version <version>` | Keeps the CVEs of a version. Requires `--product`. |
| `--ecosystem <ecosystem>` | Keeps the CVEs of a package ecosystem: `npm`, `PyPI`, `Go`, `Maven`, `crates.io`. |
| `--package-name <package>` | Keeps the CVEs of a package. Requires `--ecosystem`. |
| `--ssvc-exploitation <status>` | Keeps the CVEs of one SSVC exploitation status: `none`, `poc`, `active`. |
| `--ssvc-automatable <value>` | Keeps the CVEs of one SSVC automatable value: `yes`, `no`. |
| `--from-source <source>` | Keeps the CVEs a source has data on: `nvd`, `cisa_kev`, `epss`, `vulnrichment`, `osv`, `exploitdb`, `metasploit`, `nuclei`. |
| `-l`, `--limit <n>` | Maximum number of results, 20 by default. |
| `-f`, `--format <format>` | Output format: `table` (the default) or `json`. |
| `--sort <key>` | Sorts by `cvss`, `epss`, `published` (publication date, the default) or `modified` (modification date). |

Example output:

```
$ vulnizard search --kev --limit 5

CVE ID             CVSS     EPSS   KEV  Published Description
----------------------------------------------------------------------------------------------------
CVE-2026-1281       9.8        -   YES 2026-01-29 A code injection in Ivanti Endpoint Manager Mob...
CVE-2026-24858      9.8        -   YES 2026-01-27 An Authentication Bypass Using an Alternate Pat...
CVE-2026-21509      7.8        -   YES 2026-01-26 Reliance on untrusted inputs in a security deci...
CVE-2026-23760      9.8        -   YES 2026-01-22 SmarterTools SmarterMail versions prior to buil...
CVE-2026-20045      8.2        -   YES 2026-01-21 A vulnerability in Cisco Unified Communications...
```

## Print a CVE and the statistics

```bash
vulnizard info CVE-2024-1234     # details of one CVE
vulnizard stats                  # statistics of the database
```

## Global options

| Option | Usage |
|---|---|
| `-c`, `--config <file>` | Path of the [configuration file](Deployment-and-configuration#configuration-file). |
| `--db <file>` | Path of the database. Overrides the configuration. |
| `-v`, `--verbose` | Verbose output. |
| `-V`, `--version` | Prints the version. |

## Server

| Command | Usage |
|---|---|
| `vulnizard serve` | Runs the web server: interface, REST API, background sync and notifications. `--bind <address>` overrides the listen address (`127.0.0.1:8000` by default). |
| `vulnizard setup-code` | Prints the one-time code that opens the setup page, while no account exists. See [Installation](Installation#create-the-administrator). |
| `vulnizard mcp` | Runs an MCP server on stdio. `--allow-write` also gives the write tools. See [MCP server](MCP-server#connect-over-stdio). |

## Accounts

| Command | Usage |
|---|---|
| `vulnizard user create <name>` | Creates an account. The password is prompted. `--admin` makes an administrator. `--password-stdin` reads the password from the standard input. |
| `vulnizard user passwd <name>` | Resets the password only. Revokes sessions and API tokens, keeps the second factors. |
| `vulnizard user remove-authenticator <name>` | Removes the authenticator app and its recovery codes. |
| `vulnizard user remove-passkeys <name>` | Removes every passkey. |
| `vulnizard user reset-mfa <name>` | Removes every second factor, closes the sessions and revokes the API tokens. |
| `vulnizard user reset <name>` | Starts the account over: a new password, and the second factors, sessions and API tokens removed. |
| `vulnizard user suspend <name>` | Suspends the account: it can no longer sign in. Nothing of it is deleted. |
| `vulnizard user resume <name>` | Resumes a suspended account. |
| `vulnizard user password-sign-in on\|off` | Allows or refuses the sign-in with a password on the whole instance. `on` is the way back when the sign-on provider is lost. |

[Accounts and sign-in](Accounts-and-sign-in#administrator-actions-on-an-account) explains when to use each.

## Key and logs

| Command | Usage |
|---|---|
| `vulnizard key path` | Prints where the [key file](Deployment-and-configuration#key-file) is. |
| `vulnizard key export` | Prints the key, to back it up. The key is a secret. |
| `vulnizard log verify <file> --key <fingerprint>` | Checks a signed log export. Ends with status 0 when verified, 1 when not. See [Logs and exports](Logs-and-exports#verify-an-export). |

## Projects, applications and watchlist

The built-in help (`vulnizard <command> --help`) gives the arguments of these commands.

| Command | Subcommands | Usage |
|---|---|---|
| `vulnizard project` | `add`, `list`, `delete` | Manages projects. They live in the `default` organization. |
| `vulnizard app` | `add`, `list`, `update`, `delete` | Manages the applications of a project and their version. |
| `vulnizard watch` | `scan`, `list`, `status`, `summary` | Scans the applications for CVEs, lists the entries, updates the status of a CVE, prints a summary. |
| `vulnizard update-products` | | Extracts the affected products from the descriptions, for the CVEs that miss them. |
| `vulnizard completions` | `generate`, `projects`, `apps`, `cves` | Generates shell completions and the lists they complete from. |

On NixOS, `vulnizard-admin` runs any of these commands on the database of the service. In Docker, use `docker compose exec vulnizard vulnizard <command>`.
