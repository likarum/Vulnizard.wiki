# Deployment and configuration

Vulnizard is one binary and one SQLite file, with no external service (no PostgreSQL, Redis, Airflow or JS build). The pages are compiled into the binary and the scheduler runs in-process. The server listens in clear: put a reverse proxy with HTTPS in front and set `web.base_url` to the public URL.

To start an instance for the first time, follow [Installation](Installation). This page covers what a lasting deployment needs: the proxy, the key file and the configuration file.

## Reverse proxy and HTTPS

Behind a reverse proxy with HTTPS:

1. Set `web.base_url` to the public URL.
2. Set `web.secure_cookies = true`.
3. Make the proxy forward the original `Host` header.
4. Make the proxy send `X-Forwarded-For`. Vulnizard counts failed sign-ins per client address.
5. If the proxy runs on another machine, list its address in `web.trusted_proxies`. A proxy on the same machine (loopback) is always trusted.

Passkeys are bound to the host of `web.base_url`. Browsers only allow them over HTTPS or on `localhost`, never on a bare IP address.

## Docker

`docker compose up -d` starts the container from the `docker-compose.yml` of the repository. `docker build -t vulnizard .` builds the image alone.

- The database lives in the `/data` volume.
- The image runs as an unprivileged user on a read-only root.
- The defaults of the image are in `docker/container.toml`. Mount your own file over `/etc/vulnizard/config.toml` to change them.
- `--build-arg VULNIZARD_COMMIT=$(git rev-parse --short=7 HEAD)` lets the instance say what commit it runs (from version 0.3.11).

## NixOS

The flake provides the module `nixosModules.default`. [Installation](Installation#start-on-nixos) shows the minimal configuration.

| Option of `services.vulnizard` | Default | Usage |
|---|---|---|
| `enable` | | Turns the service on. |
| `baseUrl` | | Public URL. An `https` URL turns on secure cookies. |
| `address` | `"127.0.0.1"` | Listen address. |
| `port` | `8000` | Listen port. |
| `openFirewall` | `false` | Opens the port in the firewall. |
| `settings` | | Any setting of `config.example.toml`, for example `settings.web.sync_interval_minutes = 120`. No secrets. |
| `keyFile` | | Path of the [key file](#key-file), passed to the service as a systemd credential. |

The service runs hardened under a dynamic user, with its database in `/var/lib/vulnizard`.

`vulnizard-admin` runs any Vulnizard command on that database, for example `sudo vulnizard-admin user create admin --admin`.

From a checkout, `nix build`, `nix run . -- --help` and `nix develop` work.

## Key file

The database stores a few secrets it must be able to read back: second-factor seeds, SMTP passwords, SSO client secrets, tokens of Git sources and webhook URLs. Vulnizard encrypts them with a key kept in a file next to the database, `<database>.key`. The server creates the file at first start, readable by its owner only.

**Keep the key file, and back it up apart from the database.** A database that holds encrypted secrets does not start without it. If the key is lost for good, the secrets are too: you reset the second factors and enter the passwords, client secrets and tokens again.

What the key protects:

- A copy of the database alone (a backup, a dump) does not reveal these secrets.
- Someone who can read both files can read the secrets. The key protects copies, and does not protect a compromised server.

`vulnizard key path` tells where the key is. `vulnizard key export` prints it, for whoever can already read the file on the server. The web interface deliberately offers no download of the key.

### Provide the key from a secret manager

The key can come from a secret manager instead of the file next to the database. It is 64 hexadecimal characters (`openssl rand -hex 32`). Provide it before the first start, or move the existing key into the secret.

- NixOS: `services.vulnizard.keyFile = config.sops.secrets."vulnizard-key".path;` (sops-nix, agenix or any file).
- Docker: mount the key and name it, for example a second volume or a secret at `/keys`, with `VULNIZARD_KEY_FILE=/keys/vulnizard.key`. The `docker-compose.yml` of the repository has a commented example.
- Elsewhere: `VULNIZARD_KEY_FILE=/path/to/key`.

## Configuration file

The configuration file is optional. Pass it with `--config`:

```bash
vulnizard --config config.toml serve
```

Settings saved in the *Admin* menu override the configuration file and apply without restart. See [Administration](Administration).

`config.example.toml` in the repository is a commented copy of every section.

### Top level, `[sync]` and `[nvd]`

| Key | Default | Usage |
|---|---|---|
| `db_path` | `"vulnizard.db"` | Path of the SQLite database. `--db` overrides it. |
| `sync.history_months` | `0` | How far back the NVD is read, in months. `0` reads the whole history. See [Vulnerability sources](Vulnerability-sources#first-import). |
| `sync.sources` | `["nvd", "cisa_kev", "epss", "vulnrichment", "distros"]` | Sources to synchronize. *Admin → Vulnerability sources* overrides it. See [Vulnerability sources](Vulnerability-sources#sources). |
| `nvd.api_key` | none | NVD API key, optional but recommended to avoid rate limiting. See [Vulnerability sources](Vulnerability-sources#nvd-api-key). |

### `[web]`

| Key | Default | Usage |
|---|---|---|
| `bind` | `"127.0.0.1:8000"` | Listen address of `vulnizard serve`. `--bind` overrides it. |
| `base_url` | `"http://127.0.0.1:8000"` | Public URL. Notification links, SSO redirect URIs, passkeys and the password reset link use it. |
| `allow_registration` | `false` | Self-registration from the interface. The first registered account becomes administrator. |
| `sync_interval_minutes` | `60` | Minutes between two background syncs. `0` means no periodic sync. |
| `secure_cookies` | `false` | Sets the Secure flag on the session cookie. Set it to `true` behind HTTPS. |
| `min_manual_sync_minutes` | `5` | Minutes before a source that just ran can be synchronized again on request. `0` means no limit. |
| `trusted_proxies` | `[]` | Reverse proxies, other than one on this machine, whose `X-Forwarded-For` tells the client address. |
| `allow_private_webhooks` | `false` | Allows notification targets and Git inventory sources on loopback or private addresses. |

### `[inventory]`

| Key | Default | Usage |
|---|---|---|
| `enabled` | `true` (from version 0.3.11) | `false` closes the [inventory](Inventory-sources): the interface shows it greyed out, and its endpoints and MCP tools answer "not found". |
| `machine_silent_days` | `7` (from version 0.3.11) | Days without a delivery before an approved [machine](Machines) counts as a defect of the instance. `0` means never. |

### `[smtp]`

The default SMTP server for the email destinations that do not define their own, and for the [password reset by email](Accounts-and-sign-in#reset-a-password-by-email). The section is optional.

| Key | Default | Usage |
|---|---|---|
| `host` | | Mail server. |
| `port` | `587` | Port 465 means implicit TLS, 25 means plain, any other means STARTTLS. |
| `username` | none | Account on the mail server. |
| `password` | none | Password of that account. |
| `from` | | Sender address, for example `"Vulnizard <vulnizard@example.org>"`. |

### `[oidc]`

One sign-on provider declared in the file, with the identifier `config`. Providers are normally added in *Admin → Single sign-on*. See [Single sign-on and provisioning](Single-sign-on-and-provisioning).

Register this redirect URI at the provider: `<web.base_url>/auth/oidc/config/callback`.

| Key | Default | Usage |
|---|---|---|
| `issuer` | | Issuer URL, for example `"https://id.example.org"`. |
| `client_id` | | Client identifier at the provider. |
| `client_secret` | | Client secret at the provider. |
| `name` | `"SSO"` | Label of the login button. |
| `scopes` | `"openid profile email groups"` | Scopes asked. |
| `auto_create` | `true` | Creates an account at the first login. |
| `link_existing_accounts` | `false` | Links to the local account of the same username. For trusted providers only. |
| `admin_group` | none | Members of this group are administrators, synchronized at each login. |
| `allowed_domains` | `[]` | Only verified emails of these domains may sign in. |
| `kind` | `"oidc"` | `"github"` for GitHub or GitHub Enterprise Server, with the issuer `https://github.com`. |
| `require_mfa` | `false` | Refuses a sign-in the provider does not say was made with two factors. |
| `mfa_acr` | `[]` | `acr` values that count as two factors, besides `amr` holding `"mfa"`. |

### Environment variables

| Variable | Usage |
|---|---|
| `VULNIZARD_KEY_FILE` | Path of the [key file](#key-file). |
| `GITHUB_TOKEN` | Vulnrichment is read from GitHub. Vulnizard sends this token to GitHub, and nowhere else, to raise its request limit. |

## Security defaults

- The server listens on loopback only.
- Self-registration is off (`web.allow_registration`).
- Webhooks cannot target private addresses (`web.allow_private_webhooks`).
- Logins are throttled per username and per client address. See [Accounts and sign-in](Accounts-and-sign-in#failed-sign-ins).
- Changing a password revokes sessions and API tokens.
