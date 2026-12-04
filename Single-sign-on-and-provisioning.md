# Single sign-on and provisioning

Vulnizard signs accounts in through any number of OpenID Connect providers and through GitHub, and lets an identity provider create accounts and groups through SCIM 2.0. An administrator sets both up in *Admin → Single sign-on*.

## Add a sign-on provider

1. Open *Admin → Single sign-on*.
2. Add a provider and choose its kind: OpenID Connect, or *GitHub* for GitHub and GitHub Enterprise Server.
3. Choose what the provider belongs to: the instance, an organization or a project. Choose the default role given at the first sign-in.
4. Register the redirect URI at the provider: `<web.base_url>/auth/oidc/<identifier>/callback`.
5. For a public provider, set the allowed email domains.

Each provider gets a button on the login page and its own redirect URI.

A provider is your own identity provider (Pocket-ID, Keycloak, Authentik, Entra ID and others) or a public one such as Google or GitLab.com.

One provider can also be declared in the configuration file. See [the `[oidc]` section](Deployment-and-configuration#oidc).

## Provider settings

### Account creation and linking

- A provider can create accounts at the first sign-in. The setting is optional.
- Administrators can follow a group of the provider.
- Vulnizard links an existing local account only when asked. The link requires the exact `preferred_username`, and never applies to an administrator or to a suspended account.

### Allowed email domains

Allowed email domains restrict who may sign in. Only verified emails count. They are mandatory to create accounts from a public provider, where anybody can register.

### Scope of a provider

A provider belongs to the instance, an organization or a project. Accounts that come from a scoped provider can only hold rights inside that scope and can never be administrators.

### Require two factors from the provider

Per provider, Vulnizard can refuse a sign-in unless the provider says it was made with two factors:

- with OpenID Connect, the ID token carries `"mfa"` in `amr`, or an `acr` listed for the provider;
- with GitHub, the account has two-factor authentication on.

The setting is off by default, because many providers say nothing.

## GitHub

GitHub and GitHub Enterprise Server are not OpenID Connect: add them with the kind *GitHub*. Vulnizard reads the identity from the GitHub API.

- The account is bound to the numeric id, so a renamed login stays the same account.
- The address is the primary verified one.
- The organizations the token may list are the groups of the account (scope `read:org`).
- `github.com` is a public provider: allowed email domains are required to create accounts.

## Sessions and sign-out

SSO sessions last 12 hours. A change at the provider applies at the next sign-in. It does not revoke API tokens or a local password: suspend the account in *Admin → Users* to cut access at once.

Signing out of a session opened by a provider goes on to the provider, when the provider publishes where a session is closed (`end_session_endpoint`). Vulnizard closes its own session in any case.

## Checks on the ID token

Vulnizard checks the signature of the ID token against the keys the provider publishes (`jwks_uri`), on top of its issuer, audience, expiry and nonce.

A provider that publishes no keys is still accepted, for what its token endpoint answers over TLS, and the log says so.

## Refuse passwords on the whole instance

An administrator signed in through a provider of the instance can refuse the sign-in with a password, in *Admin → Single sign-on*. Then:

- the sign-in page only shows the providers and the passkey;
- nobody registers with a password;
- the API takes tokens only;
- sessions already open stay.

When the provider is lost, allow passwords again on the server:

```bash
vulnizard user password-sign-in on
```

## SCIM 2.0 provisioning

Through SCIM, your identity provider creates, updates and deactivates accounts and groups. The endpoint is `<web.base_url>/scim/v2`. It supports Users, Groups, PATCH, filters and pagination.

1. Open *Admin → Single sign-on → Provisioning*.
2. Create a token. Tokens are scoped like providers: the instance, an organization or a project.
3. Give each provisioned group a role on the instance, an organization or a project.

Usernames are never renamed: a SCIM `userName` change does not change the name used in Vulnizard.
