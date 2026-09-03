# Local Caching

Two separate mechanisms share this name, and they solve different problems:

1. **The caching-server fast path in the hooks** — an admin workstation pulls packages from
   a nearby HTTP server instead of the cloud. Costs nothing to adopt.
2. **The commit-listener packages** — a service on an on-premises caching server that reacts
   to a repo commit by refreshing its own copy of the deployment tree, so the fast path has
   something current to serve.

## Why bother

A Cimian repo's package tree is large — hundreds of gigabytes at fleet scale is normal, and
individual creative-suite installers run to several gigabytes each. Two consequences:

- **Admins.** Every `git pull` that touches a pkgsinfo triggers a download of the referenced
  installer. Over a site link, or from a home connection, that is the slowest part of the
  day.
- **Clients.** Every machine on a site pulling the same 4 GB installer from the CDN on the
  same morning is a bandwidth event.

An on-site HTTP server holding a mirror of `deployment/` solves both, provided it stays
current. That "provided" is what the commit listeners are for.

## The hook fast path

Set one environment variable and `post-merge` will try local hosts before the cloud:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_CACHING_SERVERS','cache1.example.com;cache2.example.com','User')
```

The value is split on `;` or `:` and tried in order. No code change is needed to add a
server.

### How the probe works

Before the first download of a run, the hook issues an HTTP `HEAD` against
`http://<host><probe path>` with a 2-second timeout. The probe path defaults to
`/deployment/catalogs/all` and is overridable:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_CACHING_PROBE_PATH','/deployment/catalogs/All.yaml','User')
```

A status of 200, 401, 403 **or** 404 all count as reachable — the probe is establishing that
the host answers, not that the exact path exists. Anything else, including a connection
failure, moves on to the next host. The result is cached for the life of the hook run, so a
dead server costs one 2-second timeout, not one per package.

### How a download proceeds

For each installer the hook needs:

```text
>> caching server reachable: cache1.example.com (preferring over Azure)
  [cache] apps/utilities/ExampleApp-2026.03.11.msi
    [cache miss -> Azure batch] apps/creative/BigSuite-2026.02.msi
```

Cache hits are fetched over plain HTTP with a 600-second timeout, written to a
`.caching.<pid>` temp file, and moved into place only on success — a truncated transfer never
leaves a corrupt installer behind. Misses accumulate and are fetched from the cloud in one
batched call at the end of the run. The summary line reports both:

```text
  Cache hits: 12 / 15 - Azure batch: 3
```

The caching path is `http://`, unauthenticated, and is a *cache*, not the source of truth. Do
not expose it beyond your own network, and do not point `software_repo_url` at it unless you
have thought about authentication.

## The commit listeners

`local-caching/azure-commits-listener/` and `local-caching/aws-commits-listener/` are
`cimipkg` packages that install a Node.js service on a caching server. It subscribes to a
message queue, and on a commit event refreshes the server's local deployment tree.

| | Azure | AWS |
|---|-------|-----|
| Queue | Azure Service Bus | Amazon SQS |
| Node dependency | `@azure/service-bus` | `@aws-sdk/client-sqs` |
| Entry point | `service-bus-listener.js` | `sqs-listener.js` |
| Refresh action | `git pull` + `azcopy sync` | `git pull` + `aws s3 sync` |

Both packages share the identical `build-info.yaml` shape:

```yaml
product:
  name: CimianCommitsListener
  version: 2025.04.16
  developer: <your-org>
  identifier: com.domain.cimian.CommitsListener
architecture: x64
install_location: C:\Program Files\
postinstall_action: none
signing_certificate: <signing-cert-subject-or-thumbprint>
```

`install_location` is `C:\Program Files\` and the payload tree is
`payload\Program Files\CimianCommitsListener\`, so the package lands at
`C:\Program Files\CimianCommitsListener`.

### What the postinstall does

```powershell
if (Get-Command npm -ErrorAction SilentlyContinue) {
    Push-Location $base
    npm install --omit=dev 2>&1 | Out-Null
    Pop-Location
}

schtasks /Create /TN $taskName /XML "$taskXml" /F | Out-Null
schtasks /Run    /TN $taskName | Out-Null
```

It installs production Node dependencies if `npm` is present, then registers
`com.domain.cimian.CommitsListener` as a SYSTEM scheduled task from
`CimianCommitsListener.ScheduledTask.xml` and starts it. It fails loudly if the task XML is
absent:

```text
Task XML missing at C:\Program Files\CimianCommitsListener\CimianCommitsListener.ScheduledTask.xml
```

### Nothing secret is in the package

This is the deliberate design point, and it is stated in both postinstall headers.
Connection strings, queue names, blob URL and SAS, bucket, region and credentials are **not**
written by the package. Supply them as machine-level environment variables — or, on AWS, via
an instance profile — before the task starts. A signed package that can be pulled from a repo
is not a secret store.

Set the machine-scope variables the listener will read, before or after install:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_SERVICE_BUS_CONNECTION','<connection string>','Machine')
```

### What ships and what you must supply

These are **samples**. What is in the repo:

- `build-info.yaml` — the `cimipkg` descriptor.
- `payload\Program Files\CimianCommitsListener\package.json` — name, `type: module`, entry
  point, and the one cloud SDK dependency.
- `scripts\postinstall.ps1` — dependency install and scheduled-task registration.

What is **not** in the repo and must be written for your environment:

- The listener itself (`service-bus-listener.js` or `sqs-listener.js`).
- `CimianCommitsListener.ScheduledTask.xml`, the scheduled-task definition the postinstall
  imports.

Treat the packages as the deployment wrapper, and write the twenty lines of listener that
suit your queue and your refresh command.

### Publishing side

The queue needs a publisher. Nothing in this repo creates one: the production pipeline as
shipped syncs storage and purges the edge, and does not post a message. If you want listeners
to react to a merge, add a step to `push-to-production-*.yml` that posts to the Service Bus
queue or the SQS queue after the sync completes — after, so a listener that reacts
immediately finds the new content already in place.

## Building the packages

Both directories are ordinary `cimipkg` sources: a `build-info.yaml`, a `payload/` tree that
mirrors the target filesystem, and a `scripts/` directory. Build them with
[cimipkg](https://github.com/windowsadmins/cimian-pkg), sign with your own certificate, and
then treat the result like any other package — a pkgsinfo, a catalog, a manifest entry
scoped to your caching servers.

Replace `<your-org>`, the `com.domain.` identifier prefix, and
`<signing-cert-subject-or-thumbprint>` before building.

## Choosing a topology

| Situation | What to run |
|-----------|-------------|
| Single site, fast link to the CDN | Nothing. The CDN is your cache |
| Admins on slow or metered links | `CIMIAN_CACHING_SERVERS` pointed at a server that mirrors `deployment/` |
| Many clients per site, large installers | A caching server per site, kept fresh by a commit listener |
| Sites with no inbound connectivity for a queue | A caching server on a schedule (`git pull` + a sync on a timer) instead of the listener |

The scheduled fallback is worth stating plainly: the listener exists to make the refresh
*prompt*, not to make it possible. A caching server that syncs every fifteen minutes gets
almost all the benefit with none of the queue infrastructure.
