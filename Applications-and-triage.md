# Applications and triage

You tell Vulnizard what you run and in which version. It lists the CVEs that affect that version, and you decide on each one: close it, accept the risk, or mark it not applicable.

## Add an application

1. Open the *Applications* view.
2. Press the **+** button at the top of the view.
3. With all projects shown, choose the project, among those you may manage.
4. Type the name and the version. The name is the product name of the CVE database: see [Name matching](#name-matching).

Vulnizard rescans the applications after every sync.

Machines can report what they run instead of you typing versions by hand. See [Inventory sources](Inventory-sources).

## Change a version

1. Open the *Applications* view.
2. Change the *Version* field of the line.
3. Save the line with the disk at its end.

The disk at the head of the column, or Enter in a field, saves every version that was changed.

Changing the version closes the CVEs it fixes.

## Decide on a vulnerability

1. Open the *Vulnerabilities* view. It lists the entries still to review first, the most severe at the top.
2. Choose a decision on the line of the entry. The decisions are icons, named by their tooltip.

| Decision | Meaning | Conditions |
|---|---|---|
| **Close** | The vulnerability is fixed. | Offered for applications added by hand only. |
| **Accept the risk** | You keep the vulnerability, with a justification. | Can hold until a day. |
| **Not applicable** | The CVE does not concern this application. | |

The [audit](Logs-and-exports#audit-of-decisions) records every decision with its author.

### Close and reported applications

An application reported by a collector closes by itself when the version reported is no longer affected. *Close* asked all the same is refused and written in the security log.

### Accept a risk until a day

A risk can be accepted until a day. The day after, the entry goes back to review by itself, so that the risk is evaluated again. The history names this event `expiry`.

Without a day, the acceptance holds until someone decides otherwise. A risk already accepted can be accepted again, which changes the day.

A [notification](Notifications#accepted-risks-that-reach-their-end) can remind you 14 days before the day.

## Vulnerabilities view

The view lists the CVEs affecting the deployed versions.

- The default filter lists those still to review.
- The other filters list those overdue and those already decided.
- The list can be narrowed to one application (`&app=<name>`) and to one severity (`&severity=critical|high|medium|low|none`). The figures of the other views lead to the list this way.
- From version 0.3.11, the list can be narrowed to what one machine reports (`&machine=<name>`). The name of an approved machine in the [Machines](Machines) view leads there.
- The view says the narrowing above the list, with a link that shows everything again.

### By application

> From version 0.3.11.

*By application* gives one line per application instead of one line per CVE. The line gives the CVE with the highest score, how many others, the known exploited and the overdue ones. The name of an application opens its CVEs. The lines are sorted by that highest score, the strongest first.

*By application* is the default above a hundred entries.

### Due column

The *Due* column says how long is left to decide: "in 12 days", "today", or a red "overdue by 5 days". It sorts, and its tooltip gives the dates.

An entry is due a number of days after its detection, according to the severity its CVE has today. [Remediation deadlines](Remediation-deadlines) gives the delays and the rules.

### Version not given

When the sources disagree on a CVE, the source that gives versions decides.

A CVE for which no source gives any version matches every version: better a false alert than a missed one. The list to review marks it *version not given*. Read the CVE before deciding.

## Applications view

The view lists what you run and in which version. Below, it lists the [inventory sources](Inventory-sources) of the project and the checklist of what they discovered.

An entry still to review that no longer matches after a source corrected its data is set aside as not applicable.

### Name matching

The name of an application is the product name of the CVE database, matched exactly, case and separators aside.

- `home_assistant` is `home-assistant`.
- `podman` is not `podman_desktop`.
- With a vendor, the products of that vendor named after the application count too, as `nginx_open_source` for `nginx`.

A package ecosystem (Go, npm, PyPI, crates.io, Maven) also matches the advisories of the package of that name, at the version.

### Applications unknown to the sources

An application marked *unknown to the sources* has no CVE recorded under its name at any version. This is not the same as having none at its version.

When the advisories of a package ecosystem know a package of that name, a button next to the mark offers to follow them. The match is the package itself or the last part of its path: `gatus` for `github.com/TwiN/gatus`.

The button attaches the application to that ecosystem and scans it again. Check that the package is the software you run before you click. Nothing is attached otherwise.
