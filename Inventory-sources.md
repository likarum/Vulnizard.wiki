# Inventory sources

An inventory source feeds a project with what is deployed, so that nobody types versions by hand. A source is a collector that pushes, a machine that enrolled, or a file in a Git repository.

> **Beta.** From version 0.3.11, the inventory is open by default. An instance that does not want it sets `[inventory] enabled = false` in the configuration file. The interface then shows it greyed out, and its endpoints and MCP tools answer "not found".

The inventory sources of a project are in its *Applications* view.

## Kinds of source

| Kind | How the inventory arrives | Credential |
|---|---|---|
| Pushed by a collector | The collector delivers with `POST /api/inventory`. Vulnizard reads nothing on your infrastructure. | A token of the source, which can do one thing: deliver the inventory of that source. |
| A machine that enrolled (beta, from version 0.3.11) | The machine signs what it delivers. Someone approves it into the project. See [Machines](Machines). | A key of its own, generated on the machine. |
| A file in a Git repository | Vulnizard downloads one file over HTTPS at each sync: Forgejo, Gitea, GitHub, GitLab, or a direct URL. | An optional read-only token. |

For a Git source, Vulnizard never clones the repository, reads nothing else and never writes.

Each delivery replaces the previous list of the source.

## Inventory format

An inventory is either this JSON document or a CycloneDX JSON SBOM:

```json
{"components":[{"name":"nginx","version":"1.30.6","vendor":"f5","exposed":true}]}
```

A name may come in several versions, for example a library of an earlier release left beside the current one. Each version is a component of its own, judged apart.

### Tools that produce an inventory

Any tool that produces a CycloneDX JSON SBOM can feed a source:

- [Syft](https://github.com/anchore/syft): `syft <image or dir> -o cyclonedx-json`
- [Trivy](https://github.com/aquasecurity/trivy)
- [sbomnix](https://github.com/tiiuae/sbomnix), on NixOS

These tools list every package they find. Mark what listens on the network with the component property `vulnizard:exposed = true`.

`vulnizard-collector` is the minimal alternative: a separate small binary that collects only what its configuration lists. See [Collector](Collector).

## Checklist of discovered components

Discovered components appear in a checklist, the most likely to matter first:

1. exposed on the network;
2. well-known service (ssh, nginx and others);
3. product with a CVE history.

A ticked component becomes a tracked application that follows the source. A new version closes the CVEs it fixes, and a removed component stops being tracked.

A source can monitor everything it reports, so that the packages of a machine do not have to be ticked one by one. Packages with nothing to review stay hidden in the *Applications* view.

Vulnizard announces a new probable service through the destinations that receive the notifications of the project and send the event *New probable service discovered*. See [Notifications](Notifications#new-probable-service-discovered).

Through MCP, `choose_components` monitors or ignores discovered components. See [MCP server](MCP-server#write-tools).

## Groups

A source belongs to a group: a tag shared by the sources that are triaged together. Without a group, a source is its own group.

- Ten identical web servers in the group `web` show each package once ("2 sources", "10 sources").
- A decision on a CVE (close, accept the risk, not applicable) holds for the whole group.
- The same package can be accepted for `web` and still to review for `db`.
- When one machine of a group is upgraded before the others, both versions are shown until the last one follows.

## System packages

Machines send only the list "package, version, release", a few kilobytes. No scanner and no vulnerability database is installed on them.

Vulnizard decides on the server, with the advisories and the version ordering of the distribution itself. Distributions backport fixes, so upstream version ranges would be wrong.

| Distribution | Releases supported | Advisories read from | Size |
|---|---|---|---|
| Debian | 11 and later | OSV | About 85 MB |
| Ubuntu (from version 0.3.11) | The releases in standard support, without the Pro archives | Canonical | About 70 MB, read in half a minute |

The source *Distribution advisories* fetches the advisories of a distribution as soon as an inventory reports packages of it, and never before.

Of Ubuntu, Vulnizard keeps only the releases that are reported. Of its kernels (some two hundred source packages, nine advisories out of ten), it keeps only the ones that are installed somewhere. A new release or a new kernel in an inventory has the advisories read again at once.

## Delete a source

Deleting an inventory source stops the tracking of what only that source reported. A machine that fed the source waits for approval again.

Delete a source in the *Applications* view, or with the MCP tool `delete_inventory_source` (from version 0.3.11).

## Archived projects

An [archived project](Projects-and-organizations#archive-a-project) refuses the reports of its collectors.
