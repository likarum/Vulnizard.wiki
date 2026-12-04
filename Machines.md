# Machines

> From version 0.3.11.

A machine that runs the [collector](Collector) can have an identity of its own instead of sharing the token of an inventory source. The machine generates a key, asks to be approved into a project, then delivers its inventory signed: four times a day, and after each change of its packages.

The feature is beta: it was tried on a test instance, never on a fleet.

## Enroll a machine

The machine runs Debian or Ubuntu, on amd64 or arm64. You need the permission *manage machines* on the organization or on a project. The roles owner and editor hold it.

### In one command

1. In Vulnizard, open the *Machines* view, section *Enroll a machine*.
2. Press the button beside the organization or the project you choose. Vulnizard creates a token valid ten minutes and fills the frame under the button with one command.
3. Paste the command on the machine, as root. It installs the collector of the version of your instance and enrolls the machine.
4. Note the fingerprint the command prints.
5. [Approve the machine](#approve-a-machine).

The same command can be pasted on several machines until the token expires. Each machine still waits for approval.

The token is written in that command, so it stays in the shell history of the machine. It is worth nothing once expired, and only ever lets a machine ask.

### Step by step

With these steps, the token is typed and written nowhere. The *Machines* view shows the same commands, folded under the one-line command, with the address of your instance and the collector of its version.

1. In the *Machines* view, press *Create an enrollment token*. The second step of the folded procedure also makes one, valid an hour.
2. On the machine, as root, install the package of the release. The script checks it against the checksums of the release.

   ```bash
   curl -fsSL https://github.com/likarum/Vulnizard/releases/latest/download/install-collector.sh | sh
   ```

   Or download `vulnizard-collector_amd64.deb` from the release and install it by hand.

   ```bash
   apt install ./vulnizard-collector_amd64.deb
   ```

3. Enroll the machine. The command asks for the token without showing it.

   ```bash
   vulnizard-collector-enroll https://vulnizard.example.org
   ```

4. Note the fingerprint the command prints. `vulnizard-collector fingerprint` prints it again.
5. [Approve the machine](#approve-a-machine).

Nothing of the procedure needs `sudo`. Root installs the package as any package, and the enrollment switches by itself to the user of the collector.

## Approve a machine

1. Open the *Machines* view. The machine shows there as waiting.
2. Compare the fingerprint with the one the machine printed.
3. Choose the project. The default is the one its token asked.
4. Choose the group. Machines of a group are triaged together: see [Groups](Inventory-sources#groups).
5. Choose whether Vulnizard monitors everything the machine reports.
6. Approve the machine with the button of its line.

To handle several machines, tick them and approve or refuse them together.

Approving creates the inventory source of the machine in the project. The first delivery leaves within a minute of the approval.

Who sees a waiting machine:

- Whoever manages the machines of its organization, or of the project its token was made for. Who manages a project only approves into that project.
- Every member sees a mark beside "Vulnizard", which tells that a machine waits.
- The destinations that send the event *Machine waiting for approval* are told. See [Notifications](Notifications#machine-waiting-for-approval).

Through MCP, `approve_machine` and `refuse_machine` do the same. See [MCP server](MCP-server#machine-tools).

## Deliveries

Nothing more is typed on the machine after the enrollment.

- The enrollment starts the first delivery, which waits for the approval. With `--wait-approval`, the collector asks again every minute for an hour, then every ten minutes, a day at most.
- Vulnizard keeps nothing the machine sends before the approval.
- After the first delivery, the timer runs `vulnizard-collector --config …` four times a day.
- A change of the installed packages (install, upgrade, removal) starts a delivery too. It leaves two minutes after `dpkg` went quiet, so an upgrade of many packages gives one delivery. See [Collector](Collector#debian-and-ubuntu-package).

In the *Machines* view, the name of an approved machine opens the vulnerabilities of what it reports.

A machine that delivered nothing for `[inventory] machine_silent_days` days (7 by default) is a [defect of the instance](Administration#defects-of-the-instance), shown beside the name like the others.

## Revoke a machine

Revoking a machine refuses its deliveries and its key for good. What it reported stays in the project until its inventory source is deleted there.

Revoke a machine that was reinstalled, or whose key may have been copied. Then enroll it again with a new key:

```bash
vulnizard-collector-enroll https://vulnizard.example.org --new-key
```

Without the package, pass `--new-key` to `vulnizard-collector enroll`.

## Replace a lost key

A machine whose key is gone (reinstalled system, state directory removed) takes its place back without a revocation.

1. Enroll the machine again, under the same name. It gets a new key.
2. In the *Machines* view, the machine waits with the mark "Asks to replace the approved machine of this name".
3. Compare the fingerprint with the one the machine printed, then approve it.

Approving revokes the key it replaces. The machine keeps its inventory source, its project and what was decided there.

- Until the approval, nothing changes for the approved machine: it still delivers with its key.
- One machine at a time may ask to replace another.
- Refuse the request when nobody reinstalled that machine: another machine asked under its name. The security log keeps the address it came from.

Deleting the inventory source of a machine in its project sends the machine back to waiting.

## Enrollment tokens

An enrollment token gives nothing but the right to ask: it reads nothing and delivers nothing.

| Token made for | Who makes it | Project of the machine |
|---|---|---|
| An organization | Who manages the machines of the organization | Chosen at approval |
| A project | Who manages the machines of that project. The right on the organization is not needed. | That project is proposed at approval. The machine still waits for approval. |

- A token expires after ten minutes to thirty days, and can be removed.
- While it enrolls, the *Machines* view lists the token hidden, with a button that shows it and one that copies it.
- Vulnizard keeps the token sealed with the key of the instance, and no longer shows it once expired.
- Vulnizard creates the token when the button is pressed.
- Enrollment tokens are created in the web interface only.

## Enrollment options

`vulnizard-collector-enroll` generates the key as the user of the collector, asks to be approved, prints the fingerprint, and turns on the timer and the watch of the installed packages.

The token is read on the terminal, on the standard input or in `$VULNIZARD_ENROLLMENT_TOKEN`. It is never an argument, and the collector does not keep it.

| Option | Accepted by | Usage |
|---|---|---|
| `--name <name>` | Both | Gives another name than the host name. |
| `--ca-file /path/ca.pem` | Both | Trusts the certificate authority of an internal PKI, for the enrollment and for every delivery after it. The file must stay readable by the user of the collector. An authority installed in the system needs nothing. |
| `--new-key` | Both | Replaces the key and the identity already there, after a revocation. |
| `--server <url>` | `vulnizard-collector enroll` | Vulnizard URL. `vulnizard-collector-enroll` takes it as its first argument. |
| `--token-stdin` | `vulnizard-collector enroll` | Reads the enrollment token on the standard input. |
| `--token-env <variable>` | `vulnizard-collector enroll` | Names the environment variable that holds the token. The default is `VULNIZARD_ENROLLMENT_TOKEN`. |
| `--state-dir <dir>` | `vulnizard-collector enroll` | Where the key and the identity are kept. The default is `/var/lib/vulnizard-collector`. |

"Both" means `vulnizard-collector-enroll`, the command of the package, and `vulnizard-collector enroll`, the subcommand it runs.

The server must be reached over HTTPS.

The key and the identity are kept in `/var/lib/vulnizard-collector`, readable by the user of the collector only.

### Installer options

`install-collector.sh` is forty lines to read first. It downloads the package and `SHA256SUMS` over HTTPS, refuses a package that is not the one listed, and installs it.

- `sh -s -- https://vulnizard.example.org` after the pipe enrolls in the same go.
- `VULNIZARD_COLLECTOR_VERSION` names a release.
- `VULNIZARD_COLLECTOR_BASE_URL` names a mirror of yours.

[Collector](Collector#debian-and-ubuntu-package) lists what the package installs.

### Enroll without the package

Without the package (another init system, a container), do the same by hand:

1. As the user that will deliver, run `vulnizard-collector enroll --server https://… --token-stdin`.
2. Run `vulnizard-collector --config collector.toml` on a schedule.

## What the design guarantees

- **The machine only ever sends.** The collector opens no port, and acts on nothing the server answers: no command, no configuration, no update comes back. A compromised server cannot make a machine do anything.
- **The machine tells only what it must.** It sends its name, its release, and the source packages with their version. `--dry-run` prints exactly what would leave.
- **No privilege.** The package runs the collector as a user of its own with no capability, a read-only system, no home, no device.
- **Nothing to pull in.** The collector is one static binary with no library of the system, and the package depends on `ca-certificates` only.
- **The key never leaves.** `enroll` generates an Ed25519 key on the machine. The server holds the public half only: a copy of its database lets nobody deliver as a machine.
- **Nobody takes the place of a machine.** The machine signs each delivery with its identifier, the time, a counter that only grows and the hash of the body. Vulnizard refuses a changed body, a wrong key, a time too far from now or a counter already used, and writes the refusal in the security log. A name held by another key is never taken by itself: the newcomer is refused while the holder waits, and waits for an approval when the holder is approved. See [Replace a lost key](#replace-a-lost-key).
- **Nothing appears by itself.** A machine waits until someone approves it into a project, and nothing it sends is kept before that.
