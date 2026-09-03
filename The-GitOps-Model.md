# The GitOps Model

The premise is one sentence: **the repository is the fleet**. Every managed application,
every version, every assignment and every piece of configuration exists as text in Git.
Machines converge against it. Nothing is applied by hand on a share, and nothing is applied
by clicking in an MDM console.

This page describes the whole loop — what a human authors, what a tool generates, what
reaches the CDN, and how a package moves from a test machine to the whole fleet.

## MDM as a dumb, approved pipe

The most consequential design decision in this repo is what Intune is *not* asked to do.

Intune delivers exactly one thing: a single signed bootstrapper (BootstrapMate) as a Win32
LOB app, assigned to one device group, delivered during the Enrollment Status Page. That
bootstrapper reads a small `management.json` manifest, lays down the Cimian agent and its
configuration, and gets out of the way. From that point the machine is Cimian's, and Cimian
answers to the repo.

```mermaid
flowchart LR
    A[Device enrols] --> B[Intune delivers BootstrapMate<br/>one Win32 LOB, one group]
    B --> C[BootstrapMate reads management.json]
    C --> D[Cimian agent + config land]
    D --> E[managedsoftwareupdate converges<br/>against the GitOps repo]
    E --> F[(CDN: catalogs, manifests, pkgs, icons)]
    G[Git repo: pkgsinfo + manifests] -->|CI: makecatalogs + sync| F
```

What this buys:

- **The app catalog never enters the MDM.** Adding an application does not touch Intune, so
  it does not touch the MDM change process, assignment ceilings, or per-app targeting.
- **The fleet is reproducible from Git.** A wiped machine reaches the same state because it
  reads the same repo.
- **Reviewable change.** A version bump is a diff. An approval is a pull-request approval.
- **One pipe to keep signed and approved.** The only artefact the MDM ever ships is
  BootstrapMate, which is why `bootstrap-to-intune.yml` exists as its own pipeline.

`management.json` is intentionally tiny — it lists the handful of payloads that must land
before the desktop appears (the Cimian agent, its config, and inventory tooling). It is not
a catalog, and it must not grow into one.

## What lives in Git, what is generated, what is published

Three categories, and confusing them is the source of most of the pain this repo guards
against.

| Category | Directories | Owner | In Git? |
|----------|-------------|-------|---------|
| Source of truth | `deployment/pkgsinfo/`, `deployment/manifests/` | Humans (and import tooling) | Yes — this is the reviewable diff |
| Generated artefact | `deployment/catalogs/` | `makecatalogs` | No — gitignored, rebuilt by CI |
| Binary payload | `deployment/pkgs/`, `deployment/icons/` | Build tooling and cloud storage | No — gitignored, mirrored by hooks |

Cimian's own `common.ps1` treats `deployment/pkgs`, `deployment/icons` and
`deployment/catalogs` as **gitignored binary caches**: in a linked worktree it junctions
them from the primary worktree rather than re-downloading, precisely because they are not
tracked content. The full reasoning and the layout details are in
[Repository Layout](Repository-Layout).

The consequence worth internalising: a pkgsinfo file in Git is a *promise* that a matching
installer exists in cloud storage. The hooks exist to make that promise verifiable at commit
time rather than at 3 a.m. on a lab machine.

## The loop, step by step

### 1. Author

An admin edits or adds a pkgsinfo under `deployment/pkgsinfo/`, or edits a manifest under
`deployment/manifests/`. A pkgsinfo names the package, its version, its catalogs, its
installer location inside `pkgs/`, and how Cimian should detect that it is already
installed.

### 2. Commit — validated locally

`pre-commit` runs a chain of gates before the commit is allowed: a structural linter, a real
`makecatalogs` run, an auto-download of any referenced-but-absent installer, and several
destructive-operation guards. Every check, its failure text and its fix are documented in
[Preflight Checks](Preflight-Checks).

### 3. Push — synced to storage

`pre-push` only syncs when you are pushing `main`/`master`. It re-runs `makecatalogs`,
uploads changed binaries to Blob or S3, and prunes storage objects no committed pkgsinfo
references any more — with a floor and a hard cap so a partial checkout cannot mass-delete
production. See [Git Hooks](Git-Hooks).

### 4. Review and merge

Branch pushes never sync. That is deliberate: a feature branch can carry a half-finished
pkgsinfo without touching shared storage. The change becomes real when it merges to `main`.

### 5. Publish — CI

A commit on `main` touching `deployment/**` triggers the production pipeline. It fetches a
pinned `makecatalogs`, rebuilds the catalogs from the committed pkgsinfo, sanitises partial
package fragments, mirrors `catalogs`, `manifests` and `pkgsinfo` to storage, and purges the
CDN. See [Pipelines](Pipelines).

### 6. Converge

Clients read `<SoftwareRepoURL>/manifests/<name>.yaml`, then
`<SoftwareRepoURL>/catalogs/<catalog>.yaml`, then download from
`<SoftwareRepoURL>/pkgs/<location>`. Those URL shapes come straight from the client source —
they are the contract the whole layout serves.

### 7. Pull — packages come back down

`post-merge` fires after every `git pull`, `git merge` and branch checkout. It reads the
pkgsinfo that just changed, extracts each installer location, and downloads exactly those
files — from an on-prem caching server first if one is reachable, from cloud storage
otherwise. You never sync a hundred gigabytes to review a version bump.

## The promotion path

Cimian's catalog vocabulary — validated by the linter in this repo and PascalCase throughout
— is:

| Catalog | Typical use |
|---------|-------------|
| `Development` | The author's own machine and a small bench of test hardware. |
| `Testing` | A broader pilot ring; the client's shipped sample config uses `Testing` as `default_catalog`. |
| `Staging` | A pre-production ring where a change sits under real-world load. |
| `Production` | The fleet. |

Promotion is an edit to the `catalogs:` list in a pkgsinfo, committed and merged like any
other change. There is no separate promotion tool in this repo, and no state outside Git:
if `catalogs` says `Production`, the item is in the Production catalog after the next
`makecatalogs` run. [Promotion and Catalogs](Promotion-And-Catalogs) covers the mechanics,
including why an item can be in more than one stage at once and what `makecatalogs` does
with an item that names no catalog at all.

## Why the guard rails exist

The naive version of this model — `git commit`, then `azcopy sync` — works until it does
not. Each guard in this repo maps to a way it stops working:

| Failure | Guard |
|---------|-------|
| Two admins push at once and the sync races itself | Cross-worktree concurrency lock with stale-PID stealing |
| A typo in `installer` type makes `makecatalogs` quietly drop the item from the catalog | `pkgsinfo-lint.py` structural validation before `makecatalogs` runs |
| A fresh clone fails `makecatalogs` with "missing installer" for every item | Auto-download of referenced installers, cache-first and batched |
| A rebase during conflict resolution lets `pre-push` delete blobs another branch still needs | Branch gate, floor, hard cap, and a deployment-directory validator |
| A repoclean'd older pkgsinfo blocks every commit forever | `resolve-superseded-pkgsinfo.py`, newest-version-safe and capped |
| A catalog build silently publishes nothing | `makecatalogs` fails the run on parse errors instead of exiting green |

Those are not hypotheticals; they are the reason each block of code is there.
[Troubleshooting](Troubleshooting) documents what each one looks like from the outside.
