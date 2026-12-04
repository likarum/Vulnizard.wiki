# Vulnizard

Vulnizard is a self-hosted vulnerability tracker: one binary and one SQLite file. You list what you run, it lists the CVEs that affect those versions, and you decide what to do about each one. It keeps the trace of who decided what, and gives AI assistants the same data and the same rights through MCP.

![A tour of the interface on demonstration data: Overview, Vulnerabilities, Overdue, Applications, History, Audit and Projects](https://raw.githubusercontent.com/likarum/Vulnizard/main/docs/tour.gif)

Vulnizard has had no independent security audit and comes with no warranty. Read the [disclaimer](https://github.com/likarum/Vulnizard/blob/main/DISCLAIMER.md) and [what has been tested](What-has-been-tested) before you rely on a feature.

## Where to go

Use it:

- [Install Vulnizard and open it for the first time](Installation)
- [Find your way in the web interface](Web-interface)
- [Add applications and decide on their vulnerabilities](Applications-and-triage)
- [Organize projects and organizations, archive a project](Projects-and-organizations)
- [Send notifications by email, ntfy, Slack or webhook](Notifications)
- [Let machines report what they run](Inventory-sources), with the [collector](Collector) and [enrolled machines](Machines)

Operate it:

- [Deploy behind a reverse proxy and configure the instance](Deployment-and-configuration)
- [Administer the instance and read its status](Administration)
- [Choose and schedule the vulnerability sources](Vulnerability-sources)
- [Manage accounts, passwords, passkeys and two-step sign-in](Accounts-and-sign-in)
- [Set up single sign-on and provisioning](Single-sign-on-and-provisioning)
- [Give roles, compose roles and invite members](Roles-and-permissions)
- [Set the remediation deadlines](Remediation-deadlines)
- [Read, export and verify the logs](Logs-and-exports)

Automate it:

- [Connect an AI assistant through MCP](MCP-server)
- [Read data through the REST API](REST-API)
- [Use the command line](Command-line)

## In the repository

- [README](https://github.com/likarum/Vulnizard/blob/main/README.md): overview of the project
- [CHANGELOG.md](https://github.com/likarum/Vulnizard/blob/main/CHANGELOG.md): what changed in each version
- [SECURITY.md](https://github.com/likarum/Vulnizard/blob/main/SECURITY.md): how to report a vulnerability
- [DISCLAIMER.md](https://github.com/likarum/Vulnizard/blob/main/DISCLAIMER.md): what the project does not promise
