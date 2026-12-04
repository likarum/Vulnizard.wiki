# Notifications

A destination sends the notifications of the projects it covers by email, ntfy, Slack or webhook. What a destination belongs to decides what it receives: the instance, an organization or a project. No project has to pick a destination.

## Add a destination to a project

1. Open the *Settings* view of the project.
2. Add a destination: email (with its own SMTP server), ntfy, Slack or webhook.
3. Check the event types the destination sends, and set a minimum CVSS if needed.
4. Save. The table saves every row together.

The table has a row per destination, a checkbox per event type and a minimum CVSS.

- A new destination starts with every event checked.
- A destination with no event checked sends nothing.
- There is no minimum CVSS by default.

## Scope of a destination

- A destination of the instance receives the notifications of every project.
- A destination of an organization receives those of its projects.
- A destination of a project receives those of that project.

Destinations of the organization or of the instance also receive the notifications of a project. Their administrators manage them, and the *Settings* of the project do not show them.

## Event types

### Changes of subscribed CVEs

The changes of the CVEs the project is [subscribed](Web-interface#subscriptions) to.

### New CVEs of the tracked applications

What a synchronization finds affecting an application of the project leaves once, with the application and its version. A webhook receives `"event": "tracked"` and the `entries`.

### Accepted risks that reach their end

A reminder 14 days before the day a risk was accepted until, and a message when it has expired and is back to review. A webhook receives `"event": "acceptance"`, with `expiring` and `expired`.

### Deadline digest

Once a day, from 07:00 UTC, a destination receives one message with every entry to review that is past its [remediation deadline](Remediation-deadlines), and those due within 3 days.

- The message covers all the projects of the destination, with a heading per project.
- It is one message a day, whatever the number of entries, applications and projects.
- It is sent for as long as something is late or close, and nothing is sent when nothing is.
- The minimum CVSS of the destination applies.
- A digest that could not be delivered is tried again within the hour.
- A webhook receives `"event": "overdue"`, with `projects`, each with its `overdue` and `due_soon`.

An [archived project](Projects-and-organizations#archive-a-project) sends no digest.

### New probable service discovered

An [inventory source](Inventory-sources#checklist-of-discovered-components) reported a component that is probably a network service.

### Machine waiting for approval

> From version 0.3.11.

A [machine](Machines#approve-a-machine) enrolled and waits for someone to approve it.

### Instance events

A destination of the instance can also send the instance events: a manual synchronization finished.

## Admin page

*Admin → Notifications* has three tabs.

| Tab | Content |
|---|---|
| *Per project* | For each project, the destinations receiving its notifications, with a test |
| *Destinations* | Every destination, of the instance, an organization or a project |
| *Delivery* | Whether targets may be on a private network |

The gear of a destination opens what it sends:

- the event types, all checked on a new destination;
- a minimum CVSS, none by default;
- whether the destination is enabled;
- for a destination of the instance, the instance events.

## Delivery

Targets on loopback or private addresses are refused by default. The *Delivery* tab, or `web.allow_private_webhooks` in the configuration file, allows them.

Email destinations that define no server of their own use the `[smtp]` section of the configuration file. See [Deployment and configuration](Deployment-and-configuration#smtp).

A destination that failed three times in a row is a [defect of the instance](Administration#defects-of-the-instance), until it answers again.

## Reading destinations through MCP

The MCP tool `list_notifications` lists the destinations of a project with what each sends. It never returns the target of a destination. See [MCP server](MCP-server#list_notifications).
