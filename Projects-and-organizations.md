# Projects and organizations

A project groups the applications and subscriptions you follow together. Projects are grouped in organizations. Roles are given on the instance, on an organization or on a project: see [Roles and permissions](Roles-and-permissions).

## Project selector

The views of *My products* follow a project selector. It shows all projects (`*`) by default and filters every view.

An account sees the projects it holds a role on. A right on one project does not show the other projects of the organization.

## Create a project

Accounts create organizations and projects in the web interface. An account [confined to the Overview](Roles-and-permissions#accounts-confined-to-the-overview) cannot create either.

Projects created with the command line (`vulnizard project …`) live in the `default` organization. Administrators can open it from the interface.

Through MCP, the write tool `create_project` creates a project. See [MCP server](MCP-server#write-tools).

## Organization page

The page of an organization holds what applies to all its projects:

- its members and pending invitations ([Roles and permissions](Roles-and-permissions#give-a-role));
- its composed roles ([Roles and permissions](Roles-and-permissions#composed-roles));
- its *Remediation deadlines* ([Remediation deadlines](Remediation-deadlines#replace-the-delays-for-an-organization));
- the two-step sign-in requirement for its members ([Accounts and sign-in](Accounts-and-sign-in#require-two-step-sign-in));
- its audit of decisions, with the state of its chain and its export ([Logs and exports](Logs-and-exports)).

## Project settings

The *Settings* view of a project holds:

- the notification destinations of the project ([Notifications](Notifications));
- the members with a right on the project only, and the invitations pending for it ([Roles and permissions](Roles-and-permissions#give-a-role)).

## Archive a project

An archived project is read-only. Whoever may delete a project may also archive it.

1. Open the *Projects* page.
2. Choose *Archive* on the project.
3. Type the name of the project in the confirmation over the page.

What archiving changes:

- The lists, figures, history and audit of the project stay readable, by the same accounts.
- Nobody decides on its vulnerabilities, adds or changes anything in it (web, API, MCP).
- The rescans leave it out: no new vulnerability, none closed.
- It refuses the reports of its collectors.
- Its accepted risks do not expire.
- It sends no digest.

*Unarchive*, on the same page and with the same right, brings the project back as it was. The next synchronization rescans it.

The security log records archiving and unarchiving.

## Delete a project

Deleting a project asks for the same confirmation as archiving: type the name of the project.

The decision history (audit) survives the deletion of a project. Only deleting the whole organization removes it.
