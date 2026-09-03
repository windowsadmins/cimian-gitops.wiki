# Troubleshooting

Symptom → cause → fix. The message text quoted here comes from the hooks and tooling as
shipped, so searching this page for a line you saw in your terminal should land you in the
right place.

## Where to look first

| Artefact | Location |
|----------|----------|
| `pre-push` upload log | `.git/logs/hook-pre-push-upload-<yyyy-MM-dd>[-N].log` |
| `post-merge` download log | `.git/logs/hook-post-merge-download-<yyyy-MM-dd>[-N].log` |
| Hook concurrency lock | `<primary .git>/logs/.hook.lockdir` (with a `pid` file inside) |
| Client logs and reports | `%ProgramData%\ManagedInstalls\logs`, `%ProgramData%\ManagedInstalls\reports` |
| Client preflight marker | `C:\ProgramData\ManagedInstalls\Logs\preflight.log` |

Both hook logs rotate: the current run writes to the unsuffixed name and is renamed with an
incrementing index when it finishes. Files older than seven days are pruned.

Reproduce a hook by hand, with full output, whenever the terminal scroll is not enough:

```powershell
pwsh -NoProfile -File githooks/azure/pre-push.ps1 --dry-run
```

## Hook and tooling problems

### `ERROR: makecatalogs not found in PATH`

`pre-commit` will not run without it. (`pre-push` only warns and continues, which is why a
push can succeed on a machine where commits are being validated by nothing.)

**Fix:** install the Cimian tools and confirm `Get-Command makecatalogs` resolves in the same
shell Git runs hooks from.

### `ERROR: azcopy not found — install with: winget install Microsoft.Azure.AZCopy.10`

**Fix:** exactly what it says. The AWS hooks need `aws` on `PATH` instead.

### The linter never seems to run

If `python`/`python3` is missing, `pre-commit` skips the lint step entirely. If Python is
present but PyYAML is not, the linter prints
`ERROR: PyYAML not available; cannot lint pkgsinfo` and **exits 0** so it never blocks a
commit it cannot check.

**Fix:** `python -m pip install pyyaml`. Expect `[pre-commit] pkgsinfo structural lint passed (N file(s))`
on a healthy run.

### `Another hook is running (pid 12345, lock: ...)`

Two hooks contending for the shared lock — often `pre-commit` in one worktree and `pre-push`
in another, since the lock lives under the primary git dir.

**Fix:** wait. A dead PID or an empty PID file is stolen automatically. If a lock genuinely
persists:

```powershell
Remove-Item -Recurse -Force '<primary .git>\logs\.hook.lockdir'
```

### `WARNING: Your git hook (pre-commit, v...) is older than required (v...)`

**Fix:** `git pull --rebase origin main`. It is a warning by design — blocking would fail the
very pull that fixes it.

## Commit is blocked

### `COMMIT BLOCKED: N structural error(s) in M pkgsinfo file(s)`

The structural linter. Every rule, message and fix is tabulated on
[Preflight Checks](Preflight-Checks).

The four that account for most of them: a wrong-case key, a lowercase catalog name,
`x86_64` instead of `x64`, and the install-loop trap on a `nopkg`/`script` item.

### `COMMIT BLOCKED: N pkgsinfo file(s) cannot be parsed.`

YAML that `makecatalogs` could not deserialize. Tabs for indentation, an unquoted colon inside
a scalar value, and a mis-indented block scalar are the usual causes.

**Fix:** repair the file. Check quickly with:

```powershell
python -c "import sys,yaml;yaml.safe_load(open(sys.argv[1],encoding='utf-8'))" deployment/pkgsinfo/apps/Broken.yaml
```

### `COMMIT BLOCKED: staged file(s) > 50MB outside recognised binary paths`

A large file staged outside `deployment/pkgs/` or `deployment/icons/`.

**Fix:** move it under `deployment/pkgs/` with a pkgsinfo, or `git restore --staged <file>`,
or widen `CIMIAN_ALLOW_BINARY_PATHS` / `CIMIAN_MAX_FILE_SIZE_MB` if it genuinely belongs.

### `COMMIT BLOCKED: N orphan package(s) found (cap is 10).`

More files under `deployment/pkgs/` than expected are unreferenced by any pkgsinfo. Almost
always one of: a partial pkgsinfo set mid-branch-switch, stale packages left by a previous
branch, or a YAML error hiding the `location:` key so the canonical list came back short.

**Fix:** get onto a complete `main`, re-run, and only then decide whether the orphans are
real. Raise `CIMIAN_ORPHAN_DELETION_CAP` for a single run if you have read the printed list
and agree with it.

### `COMMIT BLOCKED: N pkgsinfo file(s) reference packages removed from origin/main.`

`repoclean` retired those versions upstream. The blob is gone too, so downloading cannot
help.

**Fix:** `git pull --rebase origin main`.

### `COMMIT CANCELLED: N missing packages exceeds safe auto-download limit (M).`

The local package tree is broadly out of step — far more missing packages than staged
pkgsinfo would explain. The limit is `max(25, staged_pkgsinfo * 5)`.

**Fix:**

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --sync
```

### `COMMIT BLOCKED: N package(s) still missing after download.`

The installer is genuinely absent from storage, or the `location` does not match what is
there.

**Fix:** compare the `location` in the pkgsinfo against storage, paying attention to path
separators and case. The local existence check is case-insensitive, so a case mismatch can
validate on your machine and 404 for a client. Then either fix the path or upload the file:

```powershell
pwsh -NoProfile -File githooks/azure/pre-push.ps1 --path apps/utilities/ExampleApp-2026.03.11.msi
```

### `COMMIT BLOCKED: N pkgsinfo file(s) reference missing uninstaller packages.`

Same problem, uninstaller side — and there is no auto-download path for uninstallers.

**Fix:** upload the file, or correct the `uninstaller` entry.

### The hook edited my file

```text
[pre-commit] Auto-quoted tz-aware datetimes in 3 pkgsinfo file(s)
```

Expected. Unquoted timezone-aware ISO 8601 values are rewritten as quoted strings and
re-staged, because unquoted they load as timezone-aware `datetime` objects and break anything
comparing them to a naive one.

### `[pre-commit] Removed N superseded pkgsinfo (newer version present locally).`

Also expected. Those pkgsinfo pointed at installers `repoclean` retired, and a strictly newer
version of the same package is present locally with its installer intact. The newest version
is never deleted, and a sweep of more than `SUPERSEDED_CLEANUP_CAP` (default 50) aborts
without deleting anything.

**To see what it would do first:**

```powershell
makecatalogs --repo_path deployment 2>&1 | python githooks/lib/resolve-superseded-pkgsinfo.py --repo-root .
```

## Push is blocked or does nothing

### `Skipping upload — branch 'feature/x' is not main/master.`

Working as designed. Branch pushes never touch shared storage.

### `PUSH CANCELLED: non-FF merge needed. Run: git pull --rebase origin main`

Local `main` diverged from the remote and the automatic `git pull --ff-only` could not
resolve it.

**Fix:** rebase and push again.

### `Aborting pre-push — deployment/pkgs is a junction (linked worktree).`

You are pushing from a linked worktree whose caches are junctions to the primary. A
delete-sync would traverse the junction, enumerate a sparse view, and delete blobs that are
genuinely in use.

**Fix:** push from the primary worktree.

### `ABORT orphan cleanup: canonical set has only 12 pkgsinfo entries (min 50).`

The floor. A pkgsinfo count that low is indistinguishable from a broken checkout, so
destructive cloud operations refuse.

**Fix:** push from a complete clone. Adjust `CIMIAN_MIN_PKGSINFO_FOR_VALID` only if your repo
is legitimately smaller than the floor — and understand you are lowering a safety net.

### `ABORT orphan cleanup: 91 Azure orphans exceed cap (50).`

More storage objects would be deleted than the cap allows. The list is printed (first 20).

**Fix:** review it. If those deletions are genuinely intended, raise
`CIMIAN_AZURE_ORPHAN_DELETION_CAP` (or `CIMIAN_AWS_ORPHAN_DELETION_CAP`) for that one run.
Never raise it permanently.

### Everything re-uploads on every push

`--put-md5` was not applied when those blobs were first written, so `--compare-hash=MD5` has
no stored hash to compare against and every file looks different.

**Fix:** run one full sync with the hook, which always passes `--put-md5`, and subsequent
syncs will be incremental:

```powershell
pwsh -NoProfile -File githooks/azure/pre-push.ps1 --sync
```

## Pull and download problems

### Nothing downloads after a pull

```text
No ORIG_HEAD — skipping. Use --sync for full sync.
```

`post-merge` diffs `ORIG_HEAD..HEAD`, which some operations do not set.

**Fix:**

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --sync
```

### Packages land in `deployment/pkgs/pkgs/...`

A double-nested path means `--as-subdir=false` was lost. `azcopy` otherwise preserves the
source URL's last segment (`pkgs`) as a subdirectory under the destination. The shipped hook
passes it.

**Fix:** delete the stray `pkgs/pkgs` tree and re-run the hook as shipped.

### `WARNING: batch azcopy exited N — some files may not exist in Azure`

Some requested files are not in storage. If the output also contains `AADSTS`,
`Failed to perform Auto-login`, or `refresh token has expired`, the hook re-runs `az login`
once and retries automatically.

**Fix:** for a genuine auth failure, `az login` (with `--tenant` if you set
`CIMIAN_AZURE_TENANT_ID`). For genuinely absent files, see the missing-package entries above.

### The caching server is never used

The probe is a `HEAD` against `http://<host><CIMIAN_CACHING_PROBE_PATH>` with a 2-second
timeout, and only 200, 401, 403 or 404 count as reachable.

**Fix:** confirm the host answers within two seconds on plain HTTP and returns one of those
codes for the probe path; adjust `CIMIAN_CACHING_PROBE_PATH` if your server layout differs.
See [Local Caching](Local-Caching).

### `makecatalogs` says every package is missing, on a fresh clone

Expected on a clone with an empty `deployment/pkgs/`. The hooks handle it by auto-downloading
what the changed pkgsinfo reference — but a first clone has changed nothing.

**Fix:** one full sync, then work normally:

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --sync
```

## Pipeline problems

### The pipeline did not run

Both production pipelines trigger on `main` **and** a path filter of `deployment/**`. A
commit that only touches hooks, pipelines or docs is correctly ignored.

### The catalogs published are empty, or a catalog vanished

The dangerous one. `makecatalogs` deletes any catalog file whose name no longer appears in a
pkgsinfo, and writes what it finds. Point it at a path where `pkgsinfo/` is empty — a wrong
`REPO_PATH`, a sparse-checkout filter that missed `deployment`, a checkout that failed
halfway — and it writes an empty `All.yaml`, removes every named catalog, and **exits 0**.
The sync step then mirrors that emptiness with `--delete-destination=true`.

**Fix now:** re-run the pipeline from a known-good commit with the correct path. **Fix
permanently:** add a sanity gate between the build and the sync — there is a ready-made
snippet on [Pipelines](Pipelines).

### A pkgsinfo field never reaches the catalog

The pipeline's pinned `makecatalogs` predates the field. The pkgsinfo is correct, the catalog
simply does not carry the key, and nothing reports an error anywhere.

**Fix:** bump the pinned version. Review the pin every time you adopt a new field.

### Clients still see the old catalog

The CDN was not purged, or the purge failed. Both pipelines purge as their final step
(`az afd endpoint purge --content-paths '/*'` / `aws cloudfront create-invalidation --paths "/*"`).

**Fix:** check that step's result. Confirm the service principal actually holds purge or
invalidation rights.

### An anonymous request to the origin returns 404

If your origin container is private and authentication happens at the edge, this is expected
and is not evidence of a broken deployment. Test through the CDN hostname with whatever
credential the edge expects, not against the origin.

### The Intune app disappeared and came back with a new ID

By design. Every run of the bootstrap pipeline deletes any `win32LobApp` with a matching
`displayName` and creates a new one. It replaces rather than stacks, which means any manual
edit made in the Intune console is lost on the next run.

**Fix:** make the change in the pipeline.

### `Timed out waiting for SAS URL` / `Timed out waiting for commitFileSuccess`

Graph did not reach `azureStorageUriRequestSuccess` within 10 minutes, or
`commitFileSuccess` within 20. Usually transient service latency; occasionally an oversized
payload.

**Fix:** re-run the `Deploy` stage alone.

### `signtool failed (N)` or `No signing thumbprint from PrepareAgent`

The certificate did not import, or the output variable did not flow from `PrepareAgent` to
`Build`.

**Fix:** confirm the Key Vault secret exists and is a base64-encoded PFX (the step throws
`Empty secret '<name>' in '<vault>'` when it is absent), and that the `Build` stage's
`dependsOn` and `stageDependencies` expression are intact.

## Client-side problems

These are Cimian client issues rather than GitOps issues, but they are where a repo problem
surfaces.

### A machine sees no manifest

The client fetches `<software_repo_url>/manifests/<client_identifier>.yaml`. A 404 means the
identifier does not match a manifest filename, or `software_repo_url` is wrong.

**Fix:** check `%ProgramData%\ManagedInstalls\Config.yaml` and the registry override at
`HKLM\SOFTWARE\Cimian\Config` — the registry and Intune CSP can override the file, so the
file alone is not proof of the effective value.

### A package is in the repo but the client never offers it

Work down this list:

1. Is the file named `.yaml`? `makecatalogs` enumerates only that extension.
2. Does the pkgsinfo name a catalog? Without one it lands in `All` and nothing else.
3. Does the machine's manifest name a catalog that contains it?
4. Did the pipeline run and did the CDN purge succeed?
5. Does `<software_repo_url>/pkgs/<location>` actually resolve?

### A package reinstalls every cycle

A `nopkg`/`script` item with an install action and no way to tell it is done. The linter
blocks this at commit time; an item authored before the linter existed will not have been
caught.

**Fix:** add an `installcheck_script` that exits non-zero when the work is already applied,
or populate `installs`.

Once the pkgsinfo is fixed and published, the client's loop suppression releases on its own:
`makecatalogs` stamps a new `loop_fingerprint` from the item's content, and the client clears
that package's loop history the moment the fingerprint changes. No per-machine action needed.

### The preflight script does not seem to run

The package installs `C:\Program Files\Cimian\preflight.ps1` and its postinstall restricts
the ACL to `SYSTEM:(RX)`, `Administrators:(F)`, `Users:(RX)`. The shipped template writes a
run marker on every check.

**Fix:** look for `C:\ProgramData\ManagedInstalls\Logs\preflight.log`. No marker means the
file is absent or Cimian is not invoking it; a marker with nothing after it means your own
logic returned early. Note that Cimian ignores the preflight exit code for the check flow, so
a failing preflight will not announce itself — log deliberately.
