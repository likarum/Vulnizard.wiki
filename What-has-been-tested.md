# What has been tested

Vulnizard is written largely by an AI coding assistant under the direction of one person, on one
machine. This page says, feature by feature, how far each one was really verified, so that nobody
assumes more than what was done. "Works in the tests" and "works against the real service" are
different things, and several features have only the first.

Last updated for version 0.2.0 (merged, not yet tagged).

## How to read the levels

| Level | Meaning |
|---|---|
| **Real** | Exercised against the real thing: a real service, real data, a real browser or a real machine. |
| **Simulated** | Exercised end to end, but against a stand-in written for the purpose (a mock identity provider, a software authenticator, a local mail sink). |
| **Tests only** | Covered by the automated test suite through the HTTP layer or the database layer, never tried by hand or against anything real. |
| **Not tested** | Written, compiles, never run for real. May not work. |

The automated suite (about 170 tests, run on every pull request together with a build of the
container image) checks logic and regressions. It does not prove that a third-party service accepts
what Vulnizard sends.

## Features that need a third-party service

Some features only make sense with an account at another provider. The maintainer does **not** have
a subscription to most of them, which is why they are at "Simulated" or "Tests only" below. If you
use one of these, you are the first to try it for real — reports are welcome.

- Single sign-on with a real identity provider: Google, Microsoft Entra ID, Okta, GitLab, Keycloak, Authentik…
- SCIM provisioning from a real identity provider (Okta, Entra ID…)
- Slack incoming webhooks
- A real outgoing mail provider (authenticated SMTP with STARTTLS or TLS)
- A hosted ntfy topic, or any real webhook receiver
- Browser push services (operated by Mozilla, Google, Apple)
- A Git forge holding an inventory file (Forgejo, Gitea, GitHub, GitLab)
- An NVD API key (free, optional)

## Vulnerability data

| Feature | Level | What was done |
|---|---|---|
| NVD synchronization | **Real** | Run for real many times; an instance holds about 420,000 CVEs. Without API key (slower). |
| CISA KEV, EPSS | **Real** | Synchronized for real on that instance. |
| CISA Vulnrichment (SSVC) | **Real** | Synchronized for real, runs in the periodic cycle. |
| OSV, Exploit-DB, Metasploit | **Tests only** | Parsers tested on sample data. Not re-verified against the live feeds recently. |
| Nuclei templates | **Real** | The real index was read (4,711 CVEs with a template) on a throwaway database. Not yet run in the periodic cycle of a long-lived instance. |
| Debian advisories (system packages) | **Real** | The real export was parsed (191,646 advisories); a backported OpenSSH fix was recognised correctly. Preview feature, off by default. |
| Change history of a CVE, daily reports | **Tests only** | |
| Matching an application to CVEs | **Real**, with limits | Used on real applications. Matching is by substring of the product name and is approximate: false positives and false negatives exist. |
| Incremental syncs after downtime or failure | **Tests only**, partly real | Reviewed in 0.2: sources that skipped a cycle were never refreshed again, NVD lost one day in a hundred, Vulnrichment read only the first hundred changes. Fixed and covered by tests; the skip behaviour was checked for real with CISA KEV. A real multi-week interruption was not reproduced. |
| Limit on repeated sync requests | **Tests only** | |

## Web interface

| Feature | Level | What was done |
|---|---|---|
| Projects, applications, triage, subscriptions | **Real** | Used by hand on a local instance; covered by tests. |
| Evolution charts, state at a past date, audit of decisions | **Real** | Looked at by hand with real data; covered by tests. |
| Roles at instance, organization and project level | **Tests only** | Isolation between organizations was also attacked during the security audit and held. |
| Filters that apply while typing | **Real** | Driven in a real Chromium, on a full list and on a paginated one. |
| Layout on a phone | **Simulated** | Fifteen pages measured in Chromium emulating a 390 px screen, with real data: none is wider than the screen; wide tables scroll inside their box. Not tried on a real phone, nor in Safari. |
| Browsers other than Chromium | **Not tested** | Firefox and Safari were never tried. |
| Use at scale | **Not tested** | A few users, a few dozen applications. See the disclaimer. |

## Sign-in

| Feature | Level | What was done |
|---|---|---|
| Passwords, sessions, lockout rules | **Real** | By hand and by the security audit against a running instance. |
| Authenticator app (TOTP) | **Simulated** | Codes match the RFC 6238 test vectors; the flow is tested with computed codes. Not tried with a phone app. |
| Passkeys as second step, and sign-in with a passkey alone | **Simulated** | Full flow in the tests with a software authenticator, and in a real Chromium with a virtual authenticator. Not tried with a hardware key or a phone. |
| Recovery codes, requirement per instance or organization | **Tests only** | |
| OpenID Connect (SSO) | **Simulated** | Against a mock identity provider only. **No real provider was ever used: not Google, not Entra ID, not Okta, not Keycloak.** |
| Several SSO providers, per organization or project | **Simulated** | Same mock. |
| SCIM provisioning | **Tests only** | The API was called directly. No real identity provider ever provisioned an account. |
| First-run setup page and setup code | **Real**, locally | On a throwaway instance: two starts give two codes and the older one is refused; the code in the log matches `vulnizard setup-code`; the right one creates the administrator, and a replay afterwards finds no page. Not tried in the container nor on NixOS. |
| CVEs by source (list filter, sources on a CVE page) | **Tests only**, partly real | The command-line search was run on real data (420,000 CVEs); the web filter is covered by tests only. |
| Security log | **Tests only** | |
| Chained logs, signed exports, `vulnizard log verify` | **Real**, locally | On a throwaway instance: a genuine export verifies; a changed field, a removed entry and a wrong key are each refused. The migration that chains existing entries ran on a real database (85 audit entries). No independent implementation of the verification exists. |

## Notifications

| Feature | Level | What was done |
|---|---|---|
| Email | **Simulated** | Delivered to a local mail sink over plain SMTP. Never sent through a real provider; STARTTLS and TLS submission were not exercised. |
| Slack, ntfy, generic webhook | **Tests only** | Never delivered to a real Slack workspace, ntfy server or webhook receiver. |
| Browser notifications (Web Push) | **Partly real** | With a real Chrome: the subscription, the push service accepting the server's message, and the service worker fetching the inbox. The notification appearing on screen could not be observed (headless browser). Firefox and Safari push services were never tried. |
| Rules by event and CVSS | **Tests only** | |

## MCP server and API

| Feature | Level | What was done |
|---|---|---|
| MCP tools (read and write) | **Tests only** | Every tool is covered by tests, and their isolation between organizations was attacked during the security audit. |
| MCP with a real assistant | **Real**, partly | Connected to Claude Code (the tools are listed and callable). Not every tool was exercised that way. |
| Read-only REST API, tokens | **Real** | Called by hand and during the audit. |

## Inventory collection (preview, off by default)

| Feature | Level | What was done |
|---|---|---|
| Collector on Debian (`dpkg`) | **Real** | Run in a real Debian 12 system; its output delivered to a server. |
| Collector: container images, commands, listening ports | **Tests only** | |
| Inventory file in a Git repository | **Not tested** | Never read from a real forge. |
| Red Hat, Ubuntu, NixOS, Docker, Kubernetes, Helm, AWS | Not written | Planned, see the issues. |

## Deployment

| Feature | Level | What was done |
|---|---|---|
| Container image | **Real** | Built and started hardened (non-root, read-only, no capabilities) on every pull request; account creation and sign-in checked. Key on a separate volume checked by hand. |
| `docker-compose.yml` | **Real** | Started by hand once. |
| Nix package | **Real** | Built with the locked nixpkgs. Links the system SQLite, not the bundled one the tests run against. |
| NixOS module | **Not tested on a machine** | The module evaluates, with and without a key file. **It was never deployed on a real NixOS host.** |
| Behind a reverse proxy with HTTPS | **Not tested** | Never run that way, including the `X-Forwarded-For` handling. |
| Upgrade of an existing database | **Real** | Migrations run on a copy of a real database. |
| Linux x86-64 | **Real** | The only platform used. Other systems and architectures were never built or run. |

## Security

- A security audit was run against version 0.1.0 by AI agents on disposable instances, and its
  findings were fixed in 0.1.1; the fixes were reviewed by another AI agent and retested against a
  running binary.
- **No human security review has taken place.** See the
  [disclaimer](https://github.com/likarum/Vulnizard/blob/main/DISCLAIMER.md).

## Helping

If you run one of the untested features for real, open an issue saying what you used and whether it
worked. That is how a line on this page moves up a level.
