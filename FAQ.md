# FAQ

### Is this a tool, or a set of samples?

Samples. Nothing here is installed or versioned as a product: you copy the hooks and
pipelines into your own Cimian repo and replace every placeholder. The `githooks/` tree is
the most directly reusable part; the pipelines are templates; the `preflight/` and
`local-caching/` packages are skeletons that need your own logic.

### Do I have to run both the Azure and the AWS variants?

No. Pick one. Every hook, pipeline and package exists in both forms with the same names,
flags and environment variables — the difference is `azcopy` versus `aws s3`, Front Door
versus CloudFront, Service Bus versus SQS. There is one asymmetry worth knowing: the AWS
`pre-commit` does not implement stale-upstream detection.

### Why do the hooks only sync from `main`?

So a branch is genuinely free. You can push a half-finished pkgsinfo, open a draft pull
request, and rework it without ever touching shared storage or the fleet. `pre-push`,
`post-merge` and the orphan cleanups all gate on `main`/`master` for the same reason.

### Why must catalogs, pkgs and icons be gitignored?

Because they are generated or binary. `makecatalogs` rewrites every catalog file on every run
and deletes ones it no longer recognises, so a committed catalog is a snapshot that will
conflict with reality. Packages are large and immutable, and Git keeps every version forever.
The hooks treat all three as gitignored caches by default and junction them in linked
worktrees — behaviour that only makes sense for untracked content.

### Where do packages actually live, then?

In object storage, mirrored to disk by the hooks. `pre-push` uploads what changed; `post-merge`
downloads what the pkgsinfo you just pulled reference — from a local caching server first if
one is reachable, from the cloud otherwise. You never sync the whole tree to review a version
bump.

### How do I promote a package from Testing to Production?

Edit its `catalogs:` list, commit, open a pull request, merge. There is no promotion tool and
no state outside Git — the promotion history is the file's Git history, with an author and a
reviewer. An item can be in more than one stage at once, which is how you keep a pilot ring
on a new version while the fleet catches up.

### What are the valid catalog names?

`Development`, `Testing`, `Staging`, `Production` — PascalCase, and the linter enforces both
the spelling and the case. `production` and `Production` in two different files would
otherwise collapse into one catalog with an arbitrary filename.

### I came from Munki. What will I get wrong first?

Three things, in order of likelihood: writing `x86_64` instead of `x64`; using the flat
`installer_item_location` instead of the nested `installer:` mapping; and lowercasing a
catalog name. All three are caught by the linter with an explicit message — the architecture
one even says "that's Munki/macOS".

### Why does my `.yml` pkgsinfo never appear in a catalog?

`makecatalogs` enumerates `deployment/pkgsinfo/**/*.yaml` and only that extension. The linter
and the hooks accept `.yml`, so the file passes every local gate and is invisible to catalog
generation forever. Name every pkgsinfo `.yaml`.

### The hook rewrote my pkgsinfo. Why?

`pre-commit` quotes unquoted timezone-aware ISO 8601 values in staged files and re-stages
them. Unquoted, PyYAML loads `2026-04-22T17:51:22Z` as a timezone-aware `datetime`, and any
consumer that compares it against a naive `datetime` raises `TypeError` and dies. Quote them
yourself if you would rather the hook stayed out of it.

### How do I bypass a hook when I really need to?

Set one of the skip variables to `1` for that command: `SKIP_PRE_COMMIT`, `SKIP_PRE_PUSH`,
`SKIP_POST_MERGE`, `SKIP_CIMIAN_HOOKS`, `GIT_NO_VERIFY`, or `DISABLE_CUSTOM_HOOKS`. Per-hook
names are derived from the hook name, so the pattern holds for any hook. Bypassing
`pre-commit` does not stop `pre-push` from re-validating — and if a skip variable is in
someone's profile, the guard rails are gone.

### Why does the hook refuse to clean up orphans in my new repo?

`CIMIAN_MIN_PKGSINFO_FOR_VALID` defaults to 50. Below that, a directory is not trusted as an
authoritative deployment, because a small pkgsinfo set is indistinguishable from a sparse
checkout or a wrong path — and acting on that appearance deletes production. A new repo grows
into the floor. Leave it alone.

### The hook deleted a pkgsinfo file. Is that safe?

Yes, within tight rules. `resolve-superseded-pkgsinfo.py` only deletes a pkgsinfo when another
pkgsinfo with the same `name` has a strictly greater version **and** that newer version's
installer is present on disk. It never deletes the newest or only version, and any sweep of
more than 50 files aborts entirely without deleting anything. Those files were pointing at
installers `repoclean` already retired.

### Can I run the hooks from a linked worktree?

For commits, yes — the hooks junction the gitignored caches from the primary worktree so
`makecatalogs` sees the packages. For anything destructive, no: `pre-push` refuses to
delete-sync when `deployment/pkgs` is a reparse point, because the sync would traverse the
junction, enumerate a sparse view, and delete blobs that are in use. Push from the primary
worktree.

### What does the MDM actually do in this model?

One thing. Intune delivers a single signed bootstrapper as a Win32 LOB app, assigned to one
device group, during the Enrollment Status Page. That bootstrapper reads a small
`management.json`, lays down the Cimian agent and its config, and stops. The application
catalog never enters the MDM, so adding an app never touches it.

### Does the AWS variant use a different MDM?

No — there is no "AWS Intune". The Win32 LOB always goes up through Microsoft Graph. The only
thing the AWS form of `bootstrap-to-intune.yml` changes is where `management.json` is hosted
(S3 + CloudFront instead of Blob + Front Door).

### Why does the bootstrap pipeline delete the app before creating it?

Because the pipeline is the single source of truth for that app: it replaces rather than
stacks, so repeated runs cannot leave a pile of near-identical Win32 apps behind. The
practical consequence is that any manual edit made in the Intune console is lost on the next
run. Make the change in the pipeline.

### The GitHub form of the bootstrap pipeline has a TODO. Is it broken?

Incomplete on purpose. The ~150-line Graph content-upload flow is identical between the two
forms, so rather than duplicate it the GitHub file points at the Azure file's Deploy stage,
steps 4–9. Copy them across before using the GitHub form end to end.

### Why does CI run on a Windows agent even for the AWS variant?

`makecatalogs` is a Windows binary from the Cimian release, so the catalog build has to happen
on Windows regardless of where the bucket is.

### Can `makecatalogs` publish an empty catalog set by accident?

Yes, and it is the failure mode most worth guarding against. It writes what it finds and
deletes catalogs it no longer sees. Given a repo path whose `pkgsinfo/` is empty — a wrong
`REPO_PATH`, a sparse-checkout filter that missed `deployment` — it writes an empty
`All.yaml`, removes every named catalog, and exits 0. A `--delete-destination=true` sync then
propagates that to the CDN. Add a sanity gate between the build and the sync; there is one on
[Pipelines](Pipelines).

### Why does `makecatalogs` fail the whole run over one bad file?

Because a pkgsinfo that fails to parse is absent from every catalog written in that run. Green
on a silently incomplete catalog is worse than red. `--tolerate_parse_errors` exists if you
genuinely want to publish without them.

### Do I need a local caching server?

Only if bandwidth says so. The hook fast path is one environment variable
(`CIMIAN_CACHING_SERVERS`) and costs nothing to try. The commit-listener packages exist to
keep such a server *promptly* current — a caching server on a fifteen-minute timer gets most
of the same benefit with none of the queue infrastructure.

### Are secrets ever committed?

No, and the samples are built that way. The listener packages set no connection strings —
everything is read from machine-level environment variables at run time. The pipelines read
signing certificates from Key Vault or CI secrets. The `post-checkout` hook is a deliberately
empty scaffold showing where a Key Vault or Secrets Manager fetch belongs. The repo's own
`.gitignore` excludes `*.pfx`, `*.cer`, `*.env` and `*.env.*`, and yours should too.

### How do I retire old package versions?

`repoclean --keep N`, which defaults to keeping 2 and is a **dry run** unless you pass
`--remove`. It preserves anything a manifest actively references. Expect its fallout in other
people's clones: an older pkgsinfo pointing at a package that no longer exists. Stale-upstream
detection and the superseded resolver handle that automatically.

### What is a `loop_fingerprint`?

A hash of an item's own serialized catalog content, stamped by `makecatalogs` on every item.
The client remembers the fingerprint of what it last installed and clears that package's loop
history when it sees a different one. Practically: publishing a fixed pkgsinfo is what
releases loop suppression across the whole fleet, with no per-machine intervention.

### Where does the client keep its state?

`%ProgramData%\ManagedInstalls` — `Config.yaml`, `Cache\`, `catalogs\`, `manifests\`,
`icons\`, `logs\`, `reports\`, `InstallInfo.yaml`, `SelfServeManifest.yaml`. Configuration in
`Config.yaml` can be overridden from `HKLM\SOFTWARE\Cimian\Config` or by Intune CSP, so the
file alone is not proof of the effective value.
