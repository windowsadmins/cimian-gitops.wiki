# Promotion and Catalogs

Catalogs are the only thing a client reads to learn what a package *is*. Manifests say who
gets what; catalogs say what each item actually is. This page covers how catalogs are built,
what the deployment stages mean, and how a package moves between them.

## `makecatalogs` in one pass

`makecatalogs` takes a repo path — `deployment/` in this model — and does four things:

1. **Scan.** Enumerate `deployment/pkgsinfo/**/*.yaml` and deserialize each one. Anything
   that fails to parse is recorded and reported.
2. **Verify payloads.** For each item's `installer.location`, check that
   `pkgs/<location>` exists under the repo path. Same for each `uninstaller` entry that has a
   `location`. Absences become warnings.
3. **Stamp loop fingerprints.** Every item gets a `loop_fingerprint` computed from its own
   serialized catalog content. This is the fleet-wide lever for releasing the client's
   loop-guard suppression: the client remembers the fingerprint of the item it last
   installed and clears the package's loop history the moment it sees a different one. In
   practice, publishing a fixed pkgsinfo is what gets a suppressed package installing again
   everywhere — nobody has to touch individual machines.
4. **Write catalogs.** Rewrite `deployment/catalogs/<Name>.yaml` for every catalog present,
   and delete any catalog file whose name no longer appears in any pkgsinfo.

### Command line

| Flag | Aliases | Effect |
|------|---------|--------|
| `--repo_path` | `-repo_path`, `-r` | Path to the Cimian repo. If omitted, read from the client config file |
| `--skip_payload_check` | `-s` | Do not check for installer/uninstaller files |
| `--hash_check` | | Validate hash and size against the pkgsinfo — slow |
| `--silent` | `-q` | Minimise output |
| `--tolerate_parse_errors` | | Write catalogs even though some pkgsinfo failed to parse; those items are omitted |
| `-V` | | Print version and exit |

The hooks always invoke it as:

```powershell
makecatalogs --repo_path deployment --silent
```

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | Catalogs written. Payload warnings may still have been printed |
| `0` | Also returned with `--tolerate_parse_errors` when some pkgsinfo were skipped |
| `1` | One or more pkgsinfo failed to parse (without `--tolerate_parse_errors`), no repo path could be resolved, or the run threw — e.g. `pkgsinfo directory not found: <path>` |

A parse failure is fatal on purpose. A package that fails to parse is absent from every
catalog written in that run, so exiting green would let a pipeline publish a silently
incomplete catalog. The message says so:

```text
WARNING: 1 pkgsinfo skipped (parse errors); those packages are NOT in the catalogs:
WARNING: makecatalogs failed: fix the files above, or pass --tolerate_parse_errors to publish without them.
```

Payload warnings, by contrast, do **not** fail the run — which is why the git hooks parse the
output text rather than trusting the exit code.

### Warning text

Two dialects appear across the tooling, and the hooks and the superseded resolver handle
both:

```text
WARNING: <pkgsinfo path> has missing installer => pkgs/<location>
WARNING: <pkgsinfo path> has missing uninstaller => pkgs/<location>
WARNING: Error parsing <path>: <message>
```

The second form, `refers to missing installer item:`, is Munki's phrasing and is matched for
compatibility.

With `--hash_check`, two more:

```text
<path> installer size mismatch: expected <n>, actual <m>
<path> installer hash mismatch: expected <hash>, actual <hash>
```

The hash is MD5, lowercase hex. Note that a location is matched case-insensitively, so a
pkgsinfo whose `location` differs from the file only in case will validate locally and may
still 404 against a case-sensitive object store.

## What gets written

| File | Contents |
|------|----------|
| `catalogs/All.yaml` | Every item, always written, regardless of the item's own `catalogs` list |
| `catalogs/<Name>.yaml` | One file per distinct catalog name found across all pkgsinfo |

An item with no `catalogs` — or an empty list — still lands in `All`, and lands in nothing
else. That is exactly the state the linter blocks at commit time
(`Field 'catalogs' is empty — pkgsinfo won't be assigned to any catalog`), because an item
in `All` only is an item no manifest can reach through a catalog.

Catalog names are matched case-insensitively when the catalog set is built, but the file is
written with the name as it appears in the pkgsinfo. That is a good reason to keep the
linter's PascalCase rule: `production` and `Production` in two different files would
otherwise be one catalog with an arbitrary filename.

Stale catalogs are deleted:

```text
WARNING: Removed stale catalog C:\repo\deployment\catalogs\Pilot.yaml
```

Which is the desired behaviour when you retire a stage, and a disaster when the pkgsinfo set
was incomplete because you pointed the tool at the wrong path. See
[Failure modes](#failure-modes).

## The stages

The linter accepts exactly four catalog names, PascalCase:

| Stage | Who is on it | What it means |
|-------|--------------|---------------|
| `Development` | The packager's own machine, a small bench | "This installs at all." Expect breakage |
| `Testing` | A pilot ring — a lab, a team, a floor | "This installs unattended and does not obviously break." The client's shipped sample config uses `Testing` as `default_catalog` |
| `Staging` | Pre-production, ideally representative hardware | "This has survived real use." The last chance to notice a slow-burn problem |
| `Production` | The fleet | Everyone |

Nothing in the tooling enforces a *sequence*. The stages are a convention the linter
validates the spelling of; the discipline is yours.

## Promoting a package

Promotion is a text edit, a commit, and a merge. There is no promotion tool and no state
outside Git.

Author it into the first ring:

```yaml
name: ExampleApp
version: 2026.03.11
catalogs:
  - Development
installer:
  type: msi
  location: apps/utilities/ExampleApp-2026.03.11.msi
```

Widen it as confidence grows. An item may be in more than one catalog at once, which is how
you keep a pilot ring on the new version while the fleet is still being moved:

```yaml
catalogs:
  - Testing
  - Staging
```

And finally:

```yaml
catalogs:
  - Production
```

Each of those is a one-line diff on a pull request, which is the entire point: the promotion
history *is* the Git history of that file, with an author, a date and a reviewer.

### The full path from build to fleet

```mermaid
flowchart TD
    A[cimipkg builds the installer] --> B[pkgsinfo authored<br/>catalogs: Development]
    B --> C[git commit — hooks validate]
    C --> D[git push to a branch<br/>no storage side effects]
    D --> E[Pull request review]
    E --> F[Merge to main]
    F --> G[CI: makecatalogs + sync + purge]
    G --> H[Clients on Development converge]
    H --> I{Behaves?}
    I -- yes --> J[Edit catalogs: Testing → Staging → Production<br/>one PR per step]
    I -- no --> K[Fix the pkgsinfo and repeat]
    J --> G
```

Note where the binary enters: the installer reaches cloud storage from the `pre-push` hook on
an admin workstation, before or alongside the merge. The pipeline ships metadata only. That
is why `pre-commit` refuses to let a pkgsinfo reference a package it cannot find — the
metadata must never get ahead of the payload.

### Rolling back

Rolling back is promoting the previous version. Set the older pkgsinfo's `catalogs` back to
`Production` and take the new one down to `Testing` (or delete it). Two cautions:

- The older installer must still exist in storage. If `repoclean` has already retired it, the
  rollback needs the package re-uploaded — and the commit will block with
  `COMMIT BLOCKED: 1 package(s) still missing after download` until it is.
- Do not simply delete the newer pkgsinfo and expect machines to downgrade. Cimian decides
  what to install from the catalog and its own detection; consult the client documentation
  before relying on downgrade behaviour.

## Retiring old versions: `repoclean`

`repoclean` is the Cimian port of Munki's tool of the same name. It groups packages by name,
keeps the newest N, and removes the rest along with their pkgsinfo.

| Flag | Aliases | Meaning |
|------|---------|---------|
| `--repo-url` | `-r` | Repository path |
| `--keep` | `-k` | Versions to retain, default `2` |
| `--show-all` | | Show all items, including those not marked for deletion |
| `--remove` | | Actually delete — **the default is a dry run** |
| `--auto` | `-y` | Skip prompts when combined with `--remove` |

It analyses manifests first and preserves anything a manifest actively references, so an item
pinned by name is not swept out from under you.

`repoclean` is the direct cause of the most confusing hook message in this repo. When it
retires a version, the pkgsinfo and the package both go — but a clone that has not pulled yet
still holds the old pkgsinfo locally, pointing at a blob that no longer exists. Every
`makecatalogs` run then reports a missing installer, and downloading is futile.

Two mechanisms handle it:

- **Stale-upstream detection** (Azure `pre-commit`) notices the pkgsinfo exists in the merge
  base but not on `origin/main`, and tells you to pull.
- **`resolve-superseded-pkgsinfo.py`** notices a strictly newer version of the same package
  is present locally with its installer intact, deletes the dead pkgsinfo, and re-validates
  instead of blocking. It never deletes the newest version, and it aborts entirely above
  `SUPERSEDED_CLEANUP_CAP` deletions.

Both are described in full on [Preflight Checks](Preflight-Checks).

## Failure modes

### The catalog that silently produces nothing

`makecatalogs` writes what it finds and deletes catalogs it no longer sees. Point it at a
path whose `pkgsinfo/` is empty — a wrong `--repo_path`, a sparse-checkout filter that missed
`deployment`, a clone that failed halfway — and it writes an empty `All.yaml`, removes every
named catalog, and exits 0. A sync step with `--delete-destination=true` then propagates that
to the CDN, and the fleet reads an empty catalog. Add a sanity gate between build and sync;
[Pipelines](Pipelines) has one.

### The `.yml` pkgsinfo nobody sees

`makecatalogs` enumerates `*.yaml` only. The linter accepts `.yml`. A pkgsinfo saved as
`.yml` passes every local gate and is invisible to catalog generation forever. Use `.yaml`.

### The item that is only in `All`

An item with no catalogs is still written to `All.yaml`, so it looks present in the repo and
is unreachable by any manifest that names a stage. The linter blocks the empty case at commit
time; a `catalogs:` key deleted directly in a merge conflict resolution can still slip past
if the file is not re-staged.

### The catalog nobody purged

Everything can be correct in Git and in storage while clients still read the previous
catalog, because the CDN has not been purged. Both production pipelines purge as their last
step for exactly this reason. If you copy a step out of them, copy that one too.

### The tool version that predates the field

`makecatalogs` carries what it understands into the catalog. If a pipeline uses a pinned
build that predates a pkgsinfo key you have just started using, that key never reaches the
catalog: the pkgsinfo is right, the client just never sees it, and nothing anywhere reports
an error. Review the pin whenever you adopt a new field.
