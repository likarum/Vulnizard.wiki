# Collector

`vulnizard-collector` is a separate small binary that reads what is installed on a machine and delivers names and versions to a Vulnizard server, nothing else. It collects only what its configuration file lists.

To install it on Debian or Ubuntu and enroll the machine, follow [Machines](Machines#enroll-a-machine). This page is the reference of the collector: its commands, its configuration file and its package.

## Run the collector

Show what would be sent, and send nothing:

```bash
vulnizard-collector --config collector.toml --dry-run
```

Write the file of a Git source:

```bash
vulnizard-collector --config collector.toml --output inv.json
```

Deliver with the token of an inventory source created by hand:

```bash
VULNIZARD_TOKEN=… vulnizard-collector --config collector.toml --server https://vulnizard.example.org
```

Deliver as an enrolled machine (from version 0.3.11). An enrolled machine needs no token and no `--server`: it delivers where it enrolled.

```bash
vulnizard-collector --config collector.toml
```

## Configuration file

The file lists what the collector collects. The collector refuses unknown keys.

```toml
[[collect]]
type = "images"                        # image = "…" references in these files
files = ["hosts/*/services/*.nix"]

[[collect]]
type = "dpkg"                          # installed packages of Debian or Ubuntu: source package + version

[[collect]]
type = "listening"                     # programs listening on a non-loopback address → exposed

[[collect]]
type = "command"                       # JSON {"name": "version"} or a list of components
run = ["my-inventory-script"]

[filter]
include = ["nginx", "open*"]           # optional allow-list
exclude = ["internal-*"]

[rename]                               # collected name → name in the CVE database
sshd = "openssh"
[vendor]
openssh = "openbsd"
```

### `[[collect]]` types

| `type` | What it collects | Other keys | Privileges |
|---|---|---|---|
| `images` | The `image = "…"` references in the files listed | `files`: list of paths with wildcards | |
| `dpkg` | The installed packages of Debian or Ubuntu: source package and version | | None. It reads `/var/lib/dpkg/status`, which anyone may read, and runs no program. |
| `listening` | The programs listening on a non-loopback address, reported as exposed | | It runs `ss`. It only sees the programs of other users with privileges the packaged service does not have. |
| `command` | The output of a command: JSON `{"name": "version"}` or a list of components | `run`: the command and its arguments | |

Leave `listening` out of the packaged service. The server recognises the well-known services by their name.

### `[filter]`, `[rename]` and `[vendor]`

| Section | Keys | Usage |
|---|---|---|
| `[filter]` | `include`, `exclude` | `include` is an optional allow-list. `exclude` removes names. Both take wildcards. |
| `[rename]` | collected name = name in the CVE database | Renames a component, for example `sshd = "openssh"`. |
| `[vendor]` | name = vendor | Gives the vendor of a component, for example `openssh = "openbsd"`. |

## What the `dpkg` type reports

The `dpkg` type reports the source package and its version, as advisories are published. This holds also for a binary package that has its own numbering.

### Several installed versions and kernels

> From version 0.3.11.

When packages built from several versions of a source are installed, the collector reports the source once per version. Installed is all dpkg says: whether something still loads the old library cannot be read without privilege. [Keeping a machine clean](Keeping-a-machine-clean) explains how to remove such leftovers.

Of what the kernel sources build, only the kernel counts, and only the one that runs (as `uname -r` names it) when it is an installed package.

- Headers and tools left from an earlier release are no kernel.
- A newer kernel installed but not booted protects nothing.
- The collector reports the kernel under the source the advisories name (`linux`, `linux-hwe-6.8` and others), not under the signed source that wraps it.
- In a container, whose kernel is the one of the host, the collector reports no kernel unless an image is installed in it.

## Command-line options

| Option | Default | Usage |
|---|---|---|
| `-c`, `--config <file>` | | Configuration listing what to collect. |
| `--server <url>` | | Vulnizard URL. Not needed once the machine is enrolled: it delivers where it enrolled. |
| `--token-env <variable>` | `VULNIZARD_TOKEN` | Environment variable holding the token of the inventory source. |
| `--dry-run` | | Prints what would be sent, and sends nothing. |
| `--output <file>` | | Writes the inventory to a file instead of sending it. |
| `--state-dir <dir>` | `/var/lib/vulnizard-collector` | Where the key and the identity of the machine are kept. |
| `--ca-file <file>` | | Certificate authority to trust besides those of the system (PEM), for an internal PKI. |
| `--wait-approval` | | While the machine waits for approval, tries again instead of leaving: every minute for an hour, then every ten minutes, a day at most. |
| `--settle <seconds>` | `0` | Before reading the packages, waits until `dpkg` has written nothing for that long, 600 seconds at most. An upgrade under way is then read once it is over. |

Subcommands (from version 0.3.11):

| Subcommand | Usage |
|---|---|
| `enroll` | Generates the key of the machine and asks Vulnizard to approve it. See [its options](Machines#enrollment-options). |
| `fingerprint` | Prints the fingerprint of the key of the machine, to compare before approving it. |

## Debian and Ubuntu package

> From version 0.3.11.

The package installs the collector as a service that needs no privilege. Each release carries the packages for amd64 and arm64, `SHA256SUMS` and `install-collector.sh`.

| Installed | Role |
|---|---|
| `/usr/bin/vulnizard-collector` | The collector, one static binary |
| `/usr/sbin/vulnizard-collector-enroll` | Enrolls the machine: switches to the user of the collector, turns on the timer and the watch of the packages |
| `/etc/vulnizard-collector/collector.toml` | What is collected: the installed packages (`type = "dpkg"`) |
| `vulnizard-collector.service`, `vulnizard-collector.timer` | One delivery four times a day. The first one waits for the approval. The timer is off until the machine enrolls. |
| `vulnizard-collector.path` | One delivery when the installed packages change, two minutes after `dpkg` went quiet. Off until the machine enrolls. |
| User `vulnizard-collector`, `/var/lib/vulnizard-collector` | Owns the key, the identity and the counter of the machine, and nothing else |

The service runs as that user with no capability, a read-only system, no home, no device, and the network as its only way out. `systemd-analyze security vulnizard-collector.service` shows it.

The binary is static and uses no library of the system: TLS by rustls, with the certificate authorities of the system. The same package installs on any Debian or Ubuntu and depends on `ca-certificates` only.

At its first installation, the package suggests the `unattended-upgrades` setting that removes unused dependencies, when it is not set. See [Keeping a machine clean](Keeping-a-machine-clean#packages-that-nothing-needs-any-more).

### Remove the package

Removing or purging the package stops the deliveries and keeps the key of the machine in `/var/lib/vulnizard-collector`. Installed again, the package delivers as the same machine, with no new approval.

To forget a machine for good:

1. Purge the package.
2. Remove `/var/lib/vulnizard-collector`.
3. [Revoke the machine](Machines#revoke-a-machine) in Vulnizard.

Until a machine enrolls, its service is skipped: it does not fail.

### Build the package

Build a static binary (musl), then the package. `dpkg-deb` is the only tool needed.

```bash
cargo build --release --locked -p vulnizard-collector --target x86_64-unknown-linux-musl
packaging/build-deb.sh target/x86_64-unknown-linux-musl/release/vulnizard-collector 0.4.0 amd64 dist
```

The release workflow does this for amd64 and arm64 and attaches the packages, `SHA256SUMS` and `install-collector.sh` to the release.
