# Roles and permissions

Rights exist at three levels: the whole instance, an organization (all its projects) or a single project. The same four built-in roles apply at each level, besides the roles you compose. What an account holds through several roles adds up.

## Built-in roles

| Role | Figures of the Overview | Read | Decide on CVEs | Manage applications, subscriptions, notifications, inventory, machines | Manage members, delete |
|---|---|---|---|---|---|
| owner | yes | yes | yes | yes | yes |
| editor | yes | yes | yes | yes | no |
| viewer | yes | yes | no | no | no |
| executive | yes | no | no | no | no |

A right on one project gives nothing outside it. Its holder does not see the other projects of the organization, and a project owner only manages the members of that project.

Administrators of the instance manage the instance and its accounts. They see every account and give rights directly in *Admin → Users*.

## Give a role

Whoever manages the members of an organization or of a project invites a member:

1. Open the page of the organization, or the *Settings* of the project.
2. Type the name of the person and choose a role.
3. The person signs in, finds the invitation and accepts or declines it.

Nothing is granted when the name is typed: Vulnizard records an invitation. Accepting gives exactly that role, at that level.

The name of someone already in the list of members changes their role at once, as the list shows them anyway.

A role, built-in or composed, is given in four places: the member forms and their invitations, *Admin → Users*, the role of a provisioned group, and the default role of a sign-on provider.

## Invitations

The invited person finds the invitation after signing in: a mark in the page header, and *Settings → Invitations*. They see who invites them, to what and with which role.

- An invitation lasts 14 days.
- An organization or a project holds at most 50 pending invitations.
- Inviting the same name again replaces the former invitation.
- The page of the organization and the settings of the project list the pending invitations: the name as typed, the role, who invited, the dates. They cancel them there.
- An invitation that is declined, or that expired, is no longer in the list.
- An invitation is void as soon as whoever made it is suspended or no longer manages the members there. A void invitation is not shown to the invited person and cannot be accepted.
- An invitation goes with its organization or project.

### What an invitation reveals about usernames

Adding a member does not tell whether a username exists. The answer, the page and the work done are the same for an account, for a suspended account and for a name nobody bears. The security log records the name as typed, not an account.

An invitation belongs to the account that bore the name when it was made, by its identifier:

- An account created afterwards with that name (by registration, single sign-on or SCIM) never sees it and cannot accept it.
- An invitation to a name nobody bore is never claimable. It expires.
- An account that comes from a project or an organization cannot accept a role outside it, and the invitation says nothing of that either.

A manager can still learn two things, both decisions of the invited person: an accepted invitation shows the new member, and a declined one leaves the list before its expiry.

Where self-registration is open, the registration form tells anybody whether a name is taken.

## Executive role

Executive gives the *Overview* of what it is held on, and nothing else. It is held on a project, on an organization (every project of it and its "all projects"), or on the whole instance.

An executive sees the figures without a link to a list, the choice of the period, and the project and organization menus limited to what is held.

Vulnizard refuses everything else, as it does to someone without the right: Vulnerabilities, Overdue, Applications, Subscriptions, History, Audit, the settings of a project, its members, notifications, reports and exports, the pages of an organization and every form. It also refuses every address of them typed by hand.

Whoever may give viewer somewhere may give executive there.

### Accounts confined to the Overview

An account whose every role is executive, or whose composed roles only give the figures, is confined to the Overview. An administrator is never confined.

A confined account:

- loses the *CVE database* (CVEs, vendors, weaknesses);
- cannot create an organization or a project;
- keeps its own *Settings* (password, two-step sign-in, API tokens, invitations) and signing out;
- still reads on its Overview when the database was last synchronized.

Through the REST API, a confined account gets `/api/summary`, `/api/organizations/{org}/projects/{project}/summary` and `/api/summary/projects`. Every other endpoint answers 403.

Through MCP over HTTP, a confined account is offered `get_summary` and `list_projects` (names only). The other tools are not listed to it and answer "Unknown tool".

### Executive in one place, more in another

An account that is executive in one place and viewer or more in another keeps there what that role gives there. It has the CVE database as soon as one role above executive exists. Where it is executive, it only has the Overview.

At "all projects", the figures count every project the account holds a role on. The lists show the projects it reads.

## Composed roles

A composed role is a set of permissions that you choose.

The permissions are:

- see the figures (every role has it);
- read;
- decide on CVEs;
- manage projects and applications;
- delete a project;
- manage members;
- delete the organization;
- manage machines (the inventory, beta; from version 0.3.11). The built-in roles owner and editor hold it.

Two kinds of people compose roles:

- An administrator composes roles for the whole instance in *Admin → Roles*.
- Whoever manages the members of an organization composes roles for that organization and its projects, on its page.

Examples: a role that decides without managing, or a role that manages members and nothing else.

Rules:

- A role of an organization gives nothing outside of it. Giving it elsewhere is refused.
- Nobody composes or gives more than they hold.
- Nobody changes or removes the role of someone who holds more. Managing members is not a way above one's own role.
- Administrators of the instance are not held to the two rules above.
- Changing a composed role changes at once what its holders may do.
- A role still given cannot be removed: give another one first.
- The security log records the changes and removals of composed roles.
- An organization keeps at least one member with the built-in role *owner*.

Where a page shows what you hold and it is none of the built-in roles, it says what it adds up to: `custom (view, triage)`. The API answers the same text in `role`.
