# Preflight Checks

Every validation performed before a change is allowed to leave a workstation, what its
failure looks like, and how to fix it.

Two things in this repo are called "preflight" and they are unrelated. This page is mostly
about the first:

1. **The commit/push validation chain** — the gates `pre-commit` and `pre-push` apply. That
   is everything down to [The client preflight package](#the-client-preflight-package).
2. **`preflight/cimian/`** — a `cimipkg` sample that installs a script Cimian runs on the
   *client* before each `managedsoftwareupdate` check. Covered at the end.

## The `pre-commit` chain, in order

| # | Check | Blocking? |
|---|-------|-----------|
| 1 | Hook version vs `.min-version` | No — warns |
| 2 | Bypass flags | n/a — exits 0 |
| 3 | Concurrency lock | Yes |
| 4 | Staged binary size | Yes |
| 5 | Worktree cache link | No |
| 6 | Datetime auto-quote | No — fixes silently |
| 7 | Structural pkgsinfo lint | Yes |
| 8 | `makecatalogs` parse errors | Yes |
| 9 | Orphan package cleanup | Yes, if over cap |
| 10 | Stale-upstream detection | Yes |
| 11 | Auto-download volume gate | Yes, if over limit |
| 12 | Missing installers after download | Yes |
| 13 | Missing uninstallers | Yes |
| 14 | `makecatalogs` exit code | Yes |

### 1. Hook version

```text
WARNING: Your git hook (pre-commit, v2026.05.01) is older than required (v2026.06.25).
         Pull latest: git pull --rebase origin main
```

Deliberately a warning. Blocking here would fail the very pull that fixes it.

**Fix:** `git pull --rebase origin main`.

### 3. Concurrency lock

```text
Another hook is running (pid 12345, lock: C:\repo\.git\logs\.hook.lockdir).
Try again in a moment. If stuck: Remove-Item -Recurse -Force 'C:\repo\.git\logs\.hook.lockdir'
```

The lock lives under the *primary* git dir, so every linked worktree contends for the same
one — which is the point: `pre-commit` in one worktree must not race a `pre-push` in
another.

A lock whose recorded PID is no longer running is stolen automatically
(`Stealing stale hook lock (pid 12345 no longer running)`), as is one with an empty PID file
(a hook that crashed mid-acquire).

**Fix:** wait. If a genuinely stuck lock survives, delete the lock directory as the message
says.

### 4. Staged binary size

```text
COMMIT BLOCKED: staged file(s) > 50MB outside recognised binary paths:
  - 412.7MB  deployment/tools/BigInstaller.msi
```

Any staged file over `CIMIAN_MAX_FILE_SIZE_MB` whose path does not match one of the
`CIMIAN_ALLOW_BINARY_PATHS` regexes.

**Fix, in order of preference:** move it under `deployment/pkgs/` and give it a pkgsinfo;
unstage it with `git restore --staged <file>`; or widen `CIMIAN_ALLOW_BINARY_PATHS` /
`CIMIAN_MAX_FILE_SIZE_MB` if the file genuinely belongs in Git.

### 6. Datetime auto-quote

Not a failure — a silent repair, reported as:

```text
[pre-commit] Auto-quoted tz-aware datetimes in 3 pkgsinfo file(s)
```

An unquoted timezone-aware ISO 8601 scalar such as `creation_date: 2026-04-22T17:51:22Z`
loads in PyYAML as a *timezone-aware* `datetime`. Any consumer that compares it against a
naive `datetime` — a promotion script, a reporting job — raises `TypeError` and dies. The
hook rewrites the value as a quoted string in place and re-stages the file.

**Fix:** none needed. If you would rather author it correctly, quote the value yourself:

```yaml
creation_date: '2026-04-22T17:51:22Z'
```

### 7. Structural pkgsinfo lint

`lib/pkgsinfo-lint.py` runs before `makecatalogs` so schema mistakes get a readable message
instead of opaque catalog output. It reads staged files under `deployment/pkgsinfo/` ending
in `.yaml` or `.yml`, and exits non-zero on any error:

```text
  COMMIT BLOCKED: 2 structural error(s) in 1 pkgsinfo file(s)

  deployment/pkgsinfo/apps/ExampleApp-2026.03.11.yaml
    - Key 'Name' has wrong case — should be 'name'
    - Invalid catalog 'prod' (valid: Development, Production, Staging, Testing)
```

If PyYAML is not importable the linter prints
`ERROR: PyYAML not available; cannot lint pkgsinfo` and exits 0 — it will not block a commit
it cannot actually check.

#### Valid top-level keys

Identity: `name`, `display_name`, `identifier`, `version`, `description`, `category`,
`developer`, `notes`, `icon_name`, `_metadata`.
Catalog assignment: `catalogs`.
Installer descriptors: `installer`, `installer_type`, `uninstaller`,
`installer_item_location`, `installer_item_hash`, `uninstallable`.
Install behaviour: `unattended_install`, `unattended_uninstall`, `autoremove`, `OnDemand`,
`install_window`, `restart_action`, `conditional_items`.
Compatibility: `minimum_os_version`, `maximum_os_version`, `supported_architectures`.
Detection and tracking: `installs`, `blocking_applications`,
`days_untouched_before_uninstall`, `usage_tracked_paths`, `minimum_usage_history_days`.
Scripts: `preinstall_script`, `postinstall_script`, `preuninstall_script`,
`postuninstall_script`, `install_script`, `uninstall_script`, `installcheck_script`,
`uninstallcheck_script`.
Relationships: `requires`, `update_for`.

#### Valid values

| Field | Accepted values |
|-------|-----------------|
| `installer.type` (or `installer_type`) | `pkg`, `script`, `nopkg`, `msi`, `exe` |
| `catalogs[]` | `Development`, `Testing`, `Staging`, `Production` — PascalCase |
| `supported_architectures[]` | `x64` |
| `restart_action` | `None`, `RequireRestart`, `RecommendRestart` — PascalCase |
| `installer` sub-keys | `location`, `hash`, `type`, `size`, `switches`, `flags`, `subcommand`, `arguments`, `args`, `temp_dir`, `product_code`, `upgrade_code`, `installer_item_location` |

#### Every rule the linter enforces

| Rule | Message | Fix |
|------|---------|-----|
| Unknown top-level key | `Unknown top-level key 'install_scritp' (typo? not in Cimian pkgsinfo schema)` | Correct the spelling against the list above |
| Wrong-case key | `Key 'Name' has wrong case — should be 'name'` | Lowercase it |
| Missing `name` / `version` / `catalogs` | `Missing required field 'catalogs'` | Add it |
| No installer descriptor at all | `Missing required field 'installer'` | Add `installer:`, `installer_type`, or `installer_item_location`. Not required for script-only items or `requires`-only meta items |
| Empty `name` or `version` | `Field 'version' is empty` | Give it a value |
| `catalogs` not a list | `Field 'catalogs' must be a list` | Use a YAML sequence |
| Empty `catalogs: []` | `Field 'catalogs' is empty — pkgsinfo won't be assigned to any catalog` | Name at least one stage |
| Wrong-case catalog | `Catalog 'production' has wrong case — should be 'Production'` | PascalCase |
| Unknown catalog | `Invalid catalog 'QA' (valid: Development, Production, Staging, Testing)` | Use a defined stage |
| macOS architecture | `Invalid architecture 'x86_64' — Cimian uses 'x64' (that's Munki/macOS)` | `x64` |
| Other bad architecture | `Invalid architecture 'arm' (valid: x64)` | `x64` |
| Bad `restart_action` | `Invalid restart_action 'requirerestart' (valid: None, RecommendRestart, RequireRestart)` | PascalCase |
| Forced restart claimed unattended | `'restart_action: RequireRestart' cannot combine with 'unattended_install: true' — a forced restart is not unattended` | Drop one of the two |
| Unknown installer sub-key | `Unknown installer key 'lokation'` | Correct it |
| Bad installer type | `Invalid installer type 'msix' (valid: exe, msi, nopkg, pkg, script)` | Use a supported type |
| Binary type with no location | `installer type 'msi' requires an installer 'location' (or top-level 'installer_item_location')` | Add `location:` |
| `install_script` on a binary type | `install_script is ignored for type 'msi' (use preinstall_script / postinstall_script)` | Move the logic |
| Script type that does nothing | `installer type 'nopkg' has no install_script, preinstall_script, postinstall_script, uninstall_script, preuninstall_script, or postuninstall_script (nothing will execute)` | Add a script, or delete the item |
| **Install-loop trap** | `installer type 'nopkg' has an install action but no 'installcheck_script' and no 'installs' — will re-run on every managedsoftwareupdate cycle.` | Add an `installcheck_script` that exits non-zero when already applied, or populate `installs` |
| Uninstall-loop trap | `installer type 'script' has an uninstall action but no 'uninstallcheck_script' — will re-run the uninstall every check.` | Add an `uninstallcheck_script` |
| Duplicate top-level key | `Duplicate top-level key 'catalogs' (YAML drops all but the last value)` | Merge the duplicates |
| Not a mapping | `Top-level structure is not a mapping/dict` | Fix the YAML |

Both loop traps are skipped when `OnDemand` is true — an on-demand item is *supposed* to run
each time it is invoked.

The duplicate-key check is a raw text scan, not a PyYAML result: `yaml.safe_load` silently
keeps only the last value when a key repeats, so by the time the parser is done the evidence
is gone. A YAML parse error is *not* reported by the linter at all — `makecatalogs` reports
those with better messages, so the linter returns clean and lets stage 8 catch it.

### 8. `makecatalogs` parse errors

```text
COMMIT BLOCKED: 2 pkgsinfo file(s) cannot be parsed.
  WARNING: Error parsing C:\repo\deployment\pkgsinfo\apps\Broken.yaml: ...
```

A pkgsinfo that fails to deserialize is absent from every catalog written in that run.
`makecatalogs` treats that as fatal and returns 1 rather than publishing a silently
incomplete catalog:

```text
WARNING: 1 pkgsinfo skipped (parse errors); those packages are NOT in the catalogs:
WARNING: makecatalogs failed: fix the files above, or pass --tolerate_parse_errors to publish without them.
```

**Fix:** repair the YAML. Tabs, an unquoted colon inside a scalar, and a mis-indented block
scalar are the usual causes.

### 9. Orphan package cleanup

Runs on `main`/`master` only, before the missing-package handling — so the hook does not
download files it is about to delete. An "orphan" is a file under `deployment/pkgs/` whose
relative path no committed pkgsinfo names as an installer location.

Three ways it declines to act:

```text
[pre-commit] SKIP orphan cleanup: 'C:\repo\deployment\pkgs' is a junction (linked worktree cache).
[pre-commit] SKIP orphan cleanup: 'C:\repo\deployment' does not validate as a Cimian deployment.
[pre-commit] SKIP orphan cleanup: canonical pkgsinfo parse returned only 7 entries (min 50).
```

And one way it blocks:

```text
COMMIT BLOCKED: 34 orphan package(s) found (cap is 10).
This is unusual — possible causes:
  - Partial pkgsinfo set (branch switch in progress)
  - Stale local pkgs from a prior branch
  - YAML parse errors masking the installer location
```

The floor (`CIMIAN_MIN_PKGSINFO_FOR_VALID`, default 50) and the cap
(`CIMIAN_ORPHAN_DELETION_CAP`, default 10) exist for the same reason: a sparse checkout,
a wrong path, or a YAML error that hides `location:` all look exactly like "every package is
an orphan", and acting on that appearance deletes production.

**Fix:** confirm you are on a complete checkout of `main` with the full pkgsinfo set. If the
orphans are genuinely stale, delete them by hand, or raise the cap for that one run once you
have read the sample list.

### 10. Stale-upstream detection

Azure `pre-commit` only.

```text
COMMIT BLOCKED: 3 pkgsinfo file(s) reference packages removed from origin/main.
Pull first: git pull --rebase origin main

Stale pkgsinfo (will be removed on pull):
  - deployment/pkgsinfo/apps/OldApp-1.2.0.yaml
```

The hook fetches `origin/main`, computes the merge base, and for each missing-installer
warning asks whether that pkgsinfo exists in the merge base but *not* upstream. If so the
file was deleted on `main` — probably by `repoclean` — and downloading the installer is
futile because the blob is gone too.

**Fix:** `git pull --rebase origin main`.

### 11. Auto-download volume gate

```text
COMMIT CANCELLED: 180 missing packages exceeds safe auto-download limit (25).
  Run: githooks/azure/post-merge --sync
```

The limit is `max(25, staged_pkgsinfo_count * 5)`. Far more missing packages than staged
pkgsinfo means the local `pkgs` tree is broadly out of step, which is a sync problem, not a
commit problem.

**Fix:** run the suggested full sync, then commit.

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --sync
```

### 12. Missing installers after download

Under the limit, the hook downloads and re-validates. If items are still missing it tries the
superseded resolver, then blocks:

```text
COMMIT BLOCKED: 1 package(s) still missing after download.
  - apps/utilities/ExampleApp-2026.03.11.msi
Either add the package files manually or fix the pkgsinfo references.
```

**Fix:** the `location` in the pkgsinfo does not match a file that exists in storage. Either
correct the path (case and separators included) or upload the installer.

#### The superseded resolver

Before blocking, `lib/resolve-superseded-pkgsinfo.py` reads the `makecatalogs` warnings on
stdin and looks for the common benign case: an *older* pkgsinfo whose installer was retired
by `repoclean --keep N` once newer versions landed.

```text
[pre-commit] Removed 2 superseded pkgsinfo (newer version present locally).
```

Its safety rules are strict:

- A pkgsinfo is deleted **only** if another pkgsinfo with the same `name` has a strictly
  greater version **and** that newer version's own installer is present on disk.
- The newest — or only — version is never deleted.
- More than `SUPERSEDED_CLEANUP_CAP` (default 50) candidate deletions aborts the entire
  sweep and returns exit code 2, because that pattern means a bad pull or a wholesale
  `repoclean`, not routine housekeeping.

Version ordering is a faithful port of Munki's `MunkiLooseVersion`, so it matches what
`makecatalogs` itself would decide. Versions are read with a small literal-text parser rather
than PyYAML on purpose: PyYAML coerces `version: 16.110` to the float `16.11` and would
corrupt the ordering.

It recognises both warning dialects:

```text
WARNING: <ref> has missing installer => pkgs/<location>
WARNING: <ref> refers to missing installer item: <location>
```

Run it yourself, dry, to see what it would do:

```powershell
makecatalogs --repo_path deployment 2>&1 | python githooks/lib/resolve-superseded-pkgsinfo.py --repo-root .
```

Its exit codes: `0` nothing blocking remains, `1` genuine missing items remain, `2` cap
exceeded and nothing was deleted.

### 13. Missing uninstallers

```text
COMMIT BLOCKED: 1 pkgsinfo file(s) reference missing uninstaller packages.
  WARNING: ...\ExampleApp-2026.03.11.yaml has missing uninstaller => pkgs/apps/ExampleApp-uninstall.exe
Add the missing uninstaller files or update the pkgsinfo references.
```

There is no auto-download path for uninstallers.

**Fix:** upload the file, or correct the `uninstaller` entry.

### 14. `makecatalogs` exit code

```text
COMMIT BLOCKED: makecatalogs failed with exit code 1
```

Followed by the last twenty lines of output. The usual cause is a missing `pkgsinfo`
directory — `makecatalogs` throws `pkgsinfo directory not found: <path>` when the repo path
is wrong.

## The `pre-push` chain

`pre-push` re-applies the important gates against the state actually being pushed, then does
the destructive work. Beyond the shared checks (version, bypass, lock, size):

| Check | Failure | Fix |
|-------|---------|-----|
| Branch gate | `Skipping upload — branch 'feature/x' is not main/master.` | Not a failure. Only `main`/`master` syncs. |
| Fast-forward guard | `PUSH CANCELLED: non-FF merge needed. Run: git pull --rebase origin main` | Rebase onto the remote and push again |
| `makecatalogs` parse errors | `PUSH BLOCKED: parse errors in pkgsinfo` | Fix the YAML |
| Missing installers after download | `PUSH BLOCKED: 2 package(s) still missing after download` | Upload the installers or fix the locations |
| Junction guard | `Aborting pre-push — deployment/pkgs is a junction (linked worktree). Push from the primary worktree.` | Push from the primary worktree |
| Storage orphan floor | `ABORT orphan cleanup: canonical set has only 12 pkgsinfo entries (min 50).` | Get a complete checkout before pushing from that clone |
| Storage orphan cap | `ABORT orphan cleanup: 91 Azure orphans exceed cap (50).` | Review the printed list; raise `CIMIAN_AZURE_ORPHAN_DELETION_CAP` only if the deletions are genuinely intended |

If `makecatalogs` is missing entirely, `pre-push` warns and continues
(`WARNING: makecatalogs not found — skipping pkgsinfo validation`) rather than blocking the
push — the opposite of `pre-commit`, which refuses to run without it.

## Running the checks by hand

Lint what is currently staged:

```powershell
python githooks/lib/pkgsinfo-lint.py .
```

Validate the whole deployment tree the way the hooks do:

```powershell
makecatalogs --repo_path deployment --silent
```

Check without touching payload existence, when packages are deliberately absent locally:

```powershell
makecatalogs --repo_path deployment --skip_payload_check
```

Verify hashes and sizes against the pkgsinfo — slow, but the only way to catch a payload
that was replaced in place:

```powershell
makecatalogs --repo_path deployment --hash_check
```

## The client preflight package

`preflight/cimian/` is a different thing entirely: a `cimipkg` sample that installs
`C:\Program Files\Cimian\preflight.ps1`, which Cimian runs immediately before each
`managedsoftwareupdate` check — the direct equivalent of Munki's preflight on macOS.

`build-info.yaml`:

```yaml
product:
  name: CimianPreflight
  version: 2025.06.06
  developer: <your-org>
  identifier: com.domain.cimian.preflight
architecture: x64
install_location: C:\Program Files\Cimian\
postinstall_action: none
signing_certificate: <signing-cert-subject-or-thumbprint>
```

The shipped `preflight.ps1` is a harmless template. It writes a run marker to
`C:\ProgramData\ManagedInstalls\Logs\preflight.log` and, optionally, removes a conflicting
Chocolatey shim directory from the machine `PATH` so Cimian-managed packages remain the
single source of truth. It exits 0 explicitly, even though Cimian ignores the preflight exit
code for the check flow, so nothing downstream misreads a stray non-zero.

The package's `postinstall.ps1` hardens the file, because it runs every cycle as SYSTEM:

```powershell
icacls $preflight /inheritance:r
icacls $preflight /grant:r 'SYSTEM:(RX)' 'Administrators:(F)' 'Users:(RX)'
```

Two rules for anything you put in that script: keep it **fast** and keep it **idempotent**.
It runs on every check cycle on every machine in the fleet.
