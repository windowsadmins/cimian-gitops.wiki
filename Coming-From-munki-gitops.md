# Coming From munki-gitops

If you already run the Mac fleet from
[munki-gitops](https://github.com/rodchristiansen/munki-gitops), almost everything here will
feel familiar — that is the point. The two repos mirror each other so one team can operate
both fleets with one mental model.

This page is the diff.

## What is the same

- The repo is the source of truth. Manifests and pkginfo/pkgsinfo are authored; catalogs are
  generated; packages live in object storage.
- `makecatalogs` builds the catalogs, and an `All` catalog always exists.
- Promotion is an edit to a `catalogs` list, committed and merged.
- Hooks validate on commit, download on pull, sync on push, and only sync from `main`.
- The pipeline rebuilds catalogs, mirrors metadata to storage, and purges the CDN.
- `repoclean --keep N` retires old versions, and the fallout — an older pkginfo pointing at a
  package that no longer exists — is handled by a superseded resolver whose version
  comparison is a faithful port of `MunkiLooseVersion`, so ordering decisions match exactly.
- The MDM is a pipe, not the brain.

## What is different

### Hooks are PowerShell

The hook Git invokes is still an extensionless file, but it is a two-line POSIX shim that
execs PowerShell:

```sh
#!/usr/bin/env sh
exec pwsh -NoProfile -File "$(dirname "$0")/pre-commit.ps1" "$@"
```

PowerShell 7 (`pwsh`) must be on `PATH`. The `sh` interpreter comes from Git for Windows,
which Git already uses to run hooks, so the shim works from Git Bash, WSL, or a plain
`git commit` in PowerShell.

### Package formats and architecture

| | Munki | Cimian |
|---|-------|--------|
| Package types | `.pkg`, `.dmg` | `.nupkg`, `.msi`, `.exe` |
| Architecture value | `x86_64`, `arm64` | `x64` |
| Builder | `munkipkg` | `cimipkg` |

`x86_64` in a Cimian pkgsinfo is caught explicitly by the linter, with the reason spelled
out:

```text
Invalid architecture 'x86_64' — Cimian uses 'x64' (that's Munki/macOS)
```

That rule exists because it is the single most common thing a Munki admin gets wrong in their
first week.

### The installer descriptor is nested

Munki uses a flat `installer_item_location`. Cimian's native form is a nested mapping:

```yaml
installer:
  type: msi
  location: apps/utilities/ExampleApp-2026.03.11.msi
  hash: 9f2c1d4e5a6b7c8d9e0f1a2b3c4d5e6f
  product_code: '{11111111-2222-3333-4444-555555555555}'
```

The flat key is still accepted as a fallback by the linter, the hooks and the superseded
resolver — but write the nested form.

Valid `installer.type` values: `pkg`, `script`, `nopkg`, `msi`, `exe`.

### pkgsinfo is YAML, and it is `.yaml`

Munki's pkginfo is a plist. Cimian's is YAML. Two consequences that bite:

- **`makecatalogs` enumerates `*.yaml` only.** A file saved as `.yml` passes the linter,
  passes the hook, and is invisible to catalog generation forever.
- **YAML types are not plist types.** An unquoted `creation_date: 2026-04-22T17:51:22Z`
  parses as a timezone-aware datetime and crashes any consumer comparing it to a naive one.
  `pre-commit` auto-quotes those in staged files and re-stages them, silently. A plist never
  had this problem.

Duplicate top-level keys are the other YAML-specific hazard: `yaml.safe_load` keeps only the
last value and reports nothing, so the linter scans the raw text for repeats.

### Catalog names are PascalCase, and there are exactly four

`Development`, `Testing`, `Staging`, `Production`. The linter rejects both an unknown name
and a wrong-case one:

```text
Catalog 'production' has wrong case — should be 'Production'
```

Case matters more than it looks like it should: catalogs are collected case-insensitively but
the file is written with whatever spelling appeared, so `production` and `Production` in two
different pkgsinfo produce one catalog with an arbitrary filename.

### `restart_action` is a PascalCase enum

`None`, `RequireRestart`, `RecommendRestart`. And a combination the linter rejects outright:

```text
'restart_action: RequireRestart' cannot combine with 'unattended_install: true' — a forced restart is not unattended
```

### The `deployment/` prefix

Munki repos are commonly `pkgsinfo/`, `catalogs/`, `pkgs/` at the repo root. Here everything
lives under `deployment/`, and both the hooks and the pipelines assume that name. The client's
`software_repo_url` therefore typically ends in `/deployment`.

### Two `makecatalogs` warning dialects

Cimian's own phrasing differs from Munki's, and tooling in this repo matches both because a
repo can be processed by either in a mixed shop:

```text
WARNING: <ref> has missing installer => pkgs/<loc>
WARNING: <ref> refers to missing installer item: <loc>
```

### `makecatalogs` fails on parse errors

Cimian's `makecatalogs` returns 1 when any pkgsinfo failed to deserialize, and says why —
those packages are absent from the catalogs it just wrote, so a green exit would let a
pipeline publish something silently incomplete. Use `--tolerate_parse_errors` if you
genuinely want to publish without them.

It also carries flags a Munki admin will not recognise: `--skip_payload_check`,
`--hash_check`, `--tolerate_parse_errors`, and `--repo_path` (with an underscore).

### Loop fingerprints

`makecatalogs` stamps every item with a `loop_fingerprint` hashed from the item's own
serialized catalog content. The client remembers the fingerprint of what it last installed
and clears that package's loop history when it changes. There is no Munki equivalent. The
practical consequence is good news: publishing a fixed pkgsinfo releases loop suppression
across the whole fleet, with no per-machine intervention.

The related linter rule is the install-loop trap — a `nopkg`/`script` item with an install
action but no `installcheck_script` and no `installs` will re-run every cycle. Munki admins
know that failure mode; here it is caught at commit time.

### Windows-specific guard rails

Several guards exist because Windows behaves differently:

- **Junction detection.** Linked worktrees get NTFS junctions to the primary worktree's
  gitignored caches, and every destructive operation refuses to traverse a reparse point.
  A delete-sync through a junction would enumerate a sparse view and delete blobs that are in
  use.
- **Case-insensitive path matching.** Payload existence checks fall back to a
  case-insensitive scan, mirroring how `makecatalogs` behaves on NTFS. A pkgsinfo whose
  `location` differs only in case will validate locally and can still 404 against a
  case-sensitive object store.
- **`icacls` hardening** in the preflight package, because a script that runs every cycle as
  SYSTEM needs an ACL.

### Intune, not a Mac MDM

The bootstrap pipeline pushes a Win32 LOB app through Microsoft Graph. That flow —
`contentVersions`, register file, wait for a SAS URL, block-blob upload, commit
`fileEncryptionInfo`, PATCH `committedContentVersion`, assign — has no macOS analogue. It is
documented step by step on [Pipelines](Pipelines).

Both cloud variants use it: there is no "AWS Intune", so the only thing the AWS form changes
is where `management.json` is hosted.

## Vocabulary map

| Munki | Cimian |
|-------|--------|
| `munkipkg` | `cimipkg` |
| `managedsoftwareupdate` | `managedsoftwareupdate` (same name) |
| `pkginfo` (plist) | `pkgsinfo` (YAML) |
| `installer_item_location` | `installer.location` |
| `x86_64` / `arm64` | `x64` |
| `/Library/Managed Installs` | `%ProgramData%\ManagedInstalls` |
| `ManagedInstalls.plist` | `Config.yaml` (plus `HKLM\SOFTWARE\Cimian\Config` and Intune CSP) |
| `SoftwareRepoURL` | `software_repo_url` in YAML, `SoftwareRepoURL` in the registry |
| `ClientIdentifier` | `client_identifier` in YAML, `ClientIdentifier` in the registry |
| `repoclean --keep` | `repoclean --keep` (same) |

## Running both fleets

Where the two repos genuinely help each other:

- **Keep the hook environment variable names aligned.** The `CIMIAN_*` names mirror the
  munki-gitops ones deliberately; an admin who moves between clones has the same muscle
  memory.
- **Keep the stage names aligned.** Four stages, the same four words, both fleets.
- **Keep the review discipline aligned.** A promotion is a pull request on both sides, which
  means one change-management story for the whole estate.
- **Do not try to share a repo.** The layouts, schemas and tooling differ enough that a
  single repo becomes a conditional mess. Two repos, one model.
