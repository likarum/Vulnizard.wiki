# Accounts and sign-in

Administrators create and manage accounts in *Admin → Users*. Each account sets its own password, passkeys and two-step sign-in in *Settings*. Accounts are never deleted: an administrator suspends them.

Sign-in through an identity provider is on [Single sign-on and provisioning](Single-sign-on-and-provisioning). What an account may do is on [Roles and permissions](Roles-and-permissions).

## Create an account

1. Open *Admin → Users*.
2. Fill in the creation form. The form asks for the rights of the account at once. The password follows the [password rules](#password-rules).

On the server, `vulnizard user create <name>` does the same, and `--admin` makes the account an administrator.

The same page acts on several users at a time.

Self-registration from the sign-in page is off by default (`web.allow_registration`). When it is on, the first registered account becomes administrator.

## Administrator actions on an account

Each action is one operation, on the page of the account (*Admin → Users*) and on the command line. The security log records each under its own name.

| Action | What it does | Command |
|---|---|---|
| Reset the password | Changes the password only. Revokes sessions and API tokens. Keeps the second factors: a passkey still signs in without the password, and the page says so. | `vulnizard user passwd <name>` |
| Remove the authenticator | Removes the authenticator app and its recovery codes. | `vulnizard user remove-authenticator <name>` |
| Remove the passkeys | Removes every passkey of the account. | `vulnizard user remove-passkeys <name>` |
| Remove every second factor | Removes the authenticator and the passkeys, closes the sessions and revokes the API tokens. | `vulnizard user reset-mfa <name>` |
| Reset everything | Sets a new password and removes every second factor, session and API token: the account starts over. | `vulnizard user reset <name>` |
| Suspend, resume | A suspended account can no longer sign in, and loses its sessions, API tokens and logins at once. Nothing of it is deleted. | `vulnizard user suspend <name>`, `vulnizard user resume <name>` |

After a compromise, use "reset everything": it is the action that puts out whoever held the account.

The last enabled administrator cannot be removed.

To cut the access of an account that signs in through a provider, suspend it. A change at the provider only applies at the next sign-in.

## Password rules

- A new password has at least 15 characters (NIST SP 800-63B rev. 4, for a password that may be the only factor).
- There is no composition rule and no expiry.
- Vulnizard refuses the passwords that are guessed first, whatever their length: the same few characters repeated, the alphabet or a keyboard row, very common words with digits around them (`passwordpassword1`), and the username with little else.
- The check is a built-in list of common words and a few rules. It runs offline and is not a database of leaked passwords.

The rules apply when a password is chosen: setup, registration, change, creation or reset by an administrator, command line. Passwords chosen before stay valid until they are changed.

Changing a password revokes the sessions and the API tokens of the account.

## Lost password

### Reset a password by email

The sign-in page offers *Forgot your password?* when the configuration file has a mail server (`[smtp]`) and `web.base_url` is set.

- The link goes to the address of the account, works once and for 30 minutes. Vulnizard keeps it as a hash.
- Asking answers the same whether an account matches or not.
- One account is sent at most three links an hour.
- Using the link replaces the password, closes the sessions and revokes the API tokens of the account. The security log records it.
- The link opens no session, so the next sign-in still asks for a second factor.

Vulnizard sends nothing in four cases: an account without an address, a suspended account, an account of a sign-on provider, or an address shared by several accounts. An administrator resets those.

### Reset a password as an administrator

Without a mail server, or in the four cases above, an administrator resets the password in *Admin → Users*, or on the server:

```bash
vulnizard user passwd <name>
```

For the only administrator, the command line is the only way.

## Passkeys and two-step sign-in

Accounts that sign in with a password add passkeys and a second step in *Settings → Passkeys and two-step sign-in*. The page names each factor with its own link.

| Factor | How it works |
|---|---|
| Authenticator app (TOTP codes) | Set up by scanning a QR code. The setup asks for the password. The key shown waits ten minutes for its first code, after which the setup starts again. |
| Passkeys and security keys (WebAuthn) | As many as needed. A passkey also signs in on its own from the login page, without username or password. It requires the device and its PIN or biometrics, so it counts for both steps. Old security keys that cannot store accounts only serve as second step. |
| Recovery codes | Ten single-use codes, given with the first factor and renewable. Vulnizard stores them under a hash keyed with the key of the instance. |

Passkeys are bound to the host of `web.base_url`. Browsers only allow them over HTTPS or on `localhost`, never on a bare IP address. Otherwise the page only offers the authenticator app.

Accounts that only sign in through SSO are not concerned: their second step belongs to the identity provider. A provider can refuse a sign-in that was not made with two factors. See [Single sign-on and provisioning](Single-sign-on-and-provisioning#require-two-factors-from-the-provider).

### Require two-step sign-in

Two-step sign-in can be required at two levels.

- **The whole instance**, in *Admin → Users*. An account without a second factor can do nothing but set one up, and cannot remove its last one.
- **One organization**, on its page. Whoever manages its members and has a second factor themselves sets the requirement. A member without a second factor is held as under the requirement of the instance: once signed in, they can do nothing but set one up, whatever else their account gives. The organization also stays closed to them through the API and the MCP. Accounts that are not members of the organization are not concerned.

### Second factors and the API

- API tokens are not asked for a second step, but creating one asks for the password again.
- Signing in to the API with a password (HTTP Basic) is refused once a second factor is set or required by the instance.

### Lost device and no recovery code

An administrator removes the authenticator or the passkeys from the page of the account, or with the commands of the [table above](#administrator-actions-on-an-account). `vulnizard user reset-mfa <name>` removes both, closes the sessions and revokes the tokens.

## Failed sign-ins

Vulnizard counts wrong passwords per client address. Someone failing on purpose locks themselves out, and the owner of the account still signs in. Behind a reverse proxy, make the proxy send `X-Forwarded-For`.

An account also stops accepting passwords after 100 wrong ones in ten minutes, whatever the addresses they come from, until those ten minutes are over. This stops a guess spread over many addresses.

- A browser that already signed in to the account still gets in.
- A client that never did (the API with a password, a new browser) waits.

The lock is a design choice: it is short, and the alternative leaves spread guessing unbounded.

## Unused accounts

*Admin → Users* sets a number of months after which Vulnizard suspends an account that was not used. The default, 0, means never.

- "Used" means a sign-in, a session still open, an API token used through the API or the MCP, or a change of the account by an administrator.
- Accounts of a sign-on provider or of provisioning are left to the provider.
- The last administrator able to sign in is never suspended.
- The suspension removes the API tokens of the account, and the security log records it.
- Resuming the account gives it the whole delay again.

The review runs every hour.

## Account events in the security log

Every change of a sign-in factor is recorded in *Admin → Security log* and on the page of the account itself. [Logs and exports](Logs-and-exports#events-recorded) lists the events.
