# Git Hooks

Five hooks, implemented twice — once against Azure Blob Storage (`azcopy`) and once against
S3 (`aws s3`). Same hook names, same flags, same environment variables, same bypass switches.
Pick the cloud you run; the admin experience is identical.

The validation logic each hook applies is documented in detail on
[Preflight Checks](Preflight-Checks). This page covers installation, configuration, what
each hook does at the level of *behaviour*, and how to get around one when you must.

## How they run

Git invokes the extensionless file (`pre-commit`, `pre-push`, …). Each of those is a
two-line POSIX `sh` shim that execs PowerShell on its sibling `.ps1`:

```sh
#!/usr/bin/env sh
exec pwsh -NoProfile -File "$(dirname "$0")/pre-commit.ps1" "$@"
```

That indirection is what lets the hooks run from Git Bash, from WSL, or from the `sh` Git
for Windows already uses to run hooks, while the real logic stays PowerShell.

### Prerequisites

| Tool | Needed by | Install |
|------|-----------|---------|
| PowerShell 7+ (`pwsh`) | every hook | `winget install Microsoft.PowerShell` |
| `sh` on `PATH` | the shims | ships with Git for Windows |
| `makecatalogs` | `pre-commit`, `pre-push` | [windowsadmins/cimian](https://github.com/windowsadmins/cimian) releases |
| `azcopy` | Azure hooks | `winget install Microsoft.Azure.AZCopy.10` |
| `az` | Azure hooks (auth) | Azure CLI |
| `aws` | AWS hooks | AWS CLI v2 |
| `python3` (with PyYAML) | the linter and the superseded resolver | any Python 3 |

Missing `makecatalogs` is a hard stop in `pre-commit`:

```text
ERROR: makecatalogs not found in PATH
```

Missing `azcopy` is a hard stop in the Azure `pre-push` and `post-merge`. Missing Python, or
PyYAML, degrades gracefully — the linter exits 0 rather than blocking a commit it cannot
check.

## Install

Git does not use a `githooks/` directory by default. Opting in is a per-clone decision, and
that is deliberate: a hook that runs arbitrary PowerShell from the repo should be something
you enable knowingly.

Clone the repo and enter it:

```sh
git clone https://github.com/example-org/your-cimian-repo.git
cd your-cimian-repo
```

Point Git at the cloud variant you run:

```sh
git config core.hooksPath githooks/azure
```

Or, for S3:

```sh
git config core.hooksPath githooks/aws
```

Confirm it took:

```sh
git config --get core.hooksPath
```

## Configuration

Everything that might differ between organisations is an environment variable. Set them at
user scope, or in your PowerShell profile.

### Azure

| Variable | Default | Purpose |
|----------|---------|---------|
| `CIMIAN_STORAGE_ACCOUNT` | `yourstorageaccount` | Blob storage account name |
| `CIMIAN_CONTAINER` | `cimian` | Container inside that account |
| `CIMIAN_AZURE_TENANT_ID` | *(empty)* | Tenant for `az login`; empty means a plain `az login` |
| `CIMIAN_AZURE_ORPHAN_DELETION_CAP` | `50` | Maximum blobs `pre-push` may prune in one run |

The storage URL is composed as
`https://<CIMIAN_STORAGE_ACCOUNT>.blob.core.windows.net/<CIMIAN_CONTAINER>`, with the repo
mirrored underneath at `deployment/pkgs/`, `deployment/icons/`, `deployment/catalogs/`.

### AWS

| Variable | Default | Purpose |
|----------|---------|---------|
| `CIMIAN_S3_BUCKET` | `your-cimian-bucket` | Bucket name |
| `CIMIAN_S3_PREFIX` | *(empty)* | Optional key prefix inside the bucket |
| `CIMIAN_AWS_REGION` | `us-east-1` (falls back to `AWS_REGION`) | Region for signing and endpoint |
| `CIMIAN_AWS_ORPHAN_DELETION_CAP` | `50` | Maximum objects `pre-push` may prune in one run |

### Cross-cutting

| Variable | Default | Purpose |
|----------|---------|---------|
| `CIMIAN_CACHING_SERVERS` | *(empty)* | `host1;host2` HTTP caching servers tried before cloud storage on download |
| `CIMIAN_CACHING_PROBE_PATH` | `/deployment/catalogs/all` | Path used for the reachability HEAD probe |
| `CIMIAN_MAX_FILE_SIZE_MB` | `50` | Staged-binary size guard threshold |
| `CIMIAN_ALLOW_BINARY_PATHS` | `^deployment/pkgs/;^deployment/icons/` | Semicolon-separated regexes where large files are allowed |
| `CIMIAN_WORKTREE_LINK_PATHS` | `deployment\pkgs;deployment\icons;deployment\catalogs` | Paths junctioned into a linked worktree |
| `CIMIAN_MIN_PKGSINFO_FOR_VALID` | `50` | Floor below which destructive operations refuse to run |
| `CIMIAN_ORPHAN_DELETION_CAP` | `10` | Maximum *local* orphan packages a hook may delete |
| `CIMIAN_REMOTE_NAME` | `origin` | Remote used by stale-upstream detection |
| `CIMIAN_REMOTE_BRANCH` | `main` | Branch used by stale-upstream detection |
| `SUPERSEDED_CLEANUP_CAP` | `50` | Cap on superseded-pkgsinfo deletions before the sweep aborts |

Setting one, user scope:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_CACHING_SERVERS','cache1.example.com;cache2.example.com','User')
```

## What each hook does

### `pre-commit`

Runs on `git commit`. Blocks the commit on any hard failure.

1. Hook-version check against `githooks/.min-version` — warns, never blocks.
2. Bypass-flag check.
3. Concurrency lock, shared across worktrees, with stale-PID stealing.
4. Binary-size guard on staged files.
5. Worktree cache linking (a no-op in the primary worktree).
6. Datetime auto-quote: rewrites unquoted timezone-aware ISO 8601 scalars in staged pkgsinfo
   to quoted strings and re-stages the file. Silent and idempotent.
7. Structural pkgsinfo lint (`lib/pkgsinfo-lint.py`).
8. `makecatalogs --repo_path deployment --silent`, parsing its output.
9. Orphan package cleanup — `main`/`master` only, capped, junction-safe.
10. Missing-installer auto-download, delegated to `post-merge.ps1`.
11. Superseded-pkgsinfo resolution for items `repoclean` retired.
12. Stale-upstream detection (Azure variant): if local pkgsinfo reference packages already
    removed on `origin/main`, block and ask for a pull.

Every one of those, with its exact failure text and the fix, is on
[Preflight Checks](Preflight-Checks).

### `pre-push`

Runs on `git push`. This is the hook that writes to shared storage.

1. **Branch gate.** Only `main`/`master` syncs. Any other branch pushes freely with no
   storage side effects.
2. **Fast-forward guard.** If local is behind the remote it attempts `git pull --ff-only`.
   A non-fast-forward aborts the push:
   `PUSH CANCELLED: non-FF merge needed. Run: git pull --rebase origin <branch>`.
3. **`makecatalogs` re-validation**, with the same auto-download fallback as `pre-commit`.
4. **Sync.** By default only what changed since the remote-tracking ref; `--sync`/`--upload`
   forces a full hash-based sync of `pkgs` and `icons`.
5. **MD5 metadata.** Azure uploads always pass `--put-md5`. Without it a later
   `--compare-hash=MD5` has nothing to compare and re-transfers everything, every time.
6. **Orphan cleanup in cloud storage.** Objects under `deployment/pkgs/` that no committed
   pkgsinfo references are deleted, subject to a floor and a hard cap.
7. **Junction guard.** If `deployment/pkgs` is a reparse point (a linked worktree), the hook
   refuses to run a delete-sync at all — the sync would traverse the junction, enumerate a
   sparse view, and delete blobs that are genuinely in use.

Flags: `--sync` / `--upload`, `--force`, `--dry-run`, `--path <relative>`.

Azure sync flags are fixed at `--delete-destination=true`, `--exclude-pattern=*.DS_Store`,
`--put-md5`, `--compare-hash=MD5`, plus `--dry-run` when asked. The AWS variant uses
`aws s3 sync --delete --exclude '*.DS_Store'`.

Logs land in `.git/logs/hook-pre-push-upload-<date>[-N].log` and are pruned after seven days.

### `post-merge`

Runs after `git pull`, `git merge`, and `git checkout <branch>`. Downloads what the pkgsinfo
that just changed reference.

1. **Branch gate** — `main`/`master` only.
2. **Change detection** against `ORIG_HEAD`. No `ORIG_HEAD` means nothing to do; use
   `--sync` for a full sync.
3. **Caching-server probe.** If `CIMIAN_CACHING_SERVERS` is set, a HEAD request against
   `CIMIAN_CACHING_PROBE_PATH` decides reachability. A 200, 401, 403 or 404 all count as
   reachable — the probe is proving the host answers, not that the path exists.
4. **Batched download.** Azure cache misses accumulate into one
   `azcopy copy --list-of-files ... --as-subdir=false --overwrite=ifSourceNewer` call; AWS
   downloads run per file. A mid-download auth failure (`AADSTS`, expired refresh token)
   triggers one `az login` retry.
5. **Catalog and icon sync** when those directories changed.
6. **Orphan cleanup** — `main`/`master` only, capped, and skipped entirely when
   `deployment/pkgs` is a junction.

Flags: `--sync`, `--force`, `--dry-run`, `--path <relative>`.

`--force` is the nuclear option: a full download of `catalogs`, `pkgs` and `icons` with
`--delete-destination=true`, bypassing hash checks. It demands two confirmations — `y`, then
the literal string `FORCE` — and refuses to run inside a linked worktree.

Logs land in `.git/logs/hook-post-merge-download-<date>[-N].log`.

### `post-rewrite`

Git fires this after `git rebase` and `git commit --amend`. Both can re-point HEAD at
pkgsinfo referencing packages you do not have locally.

The hook reads the rewrite type Git passes as its first argument. `amend` exits immediately —
an amend does not change the set of reachable commits. Anything else (i.e. `rebase`)
delegates to `post-merge.ps1` with the same arguments, which consumes the `ORIG_HEAD` a
rebase leaves behind.

### `post-checkout`

A **scaffold**, not a finished hook. It does three real things and then stops:

1. Hook-version check.
2. Worktree cache linking.
3. `git config pull.rebase true`, to keep history linear.

The commented-out body shows where org-specific fresh-clone setup belongs — fetching secrets
from Azure Key Vault (`az keyvault secret show --vault-name ... --query value -o tsv`) or
AWS Secrets Manager (`aws secretsmanager get-secret-value --secret-id ... --query SecretString --output text`),
writing the config files your local tooling expects, and installing CLI tools. Secrets
management is org-specific by nature; fork this file rather than expecting it to work as
shipped.

## Shared machinery in `lib/common.ps1`

Every hook dot-sources it. It provides:

| Function | Behaviour |
|----------|-----------|
| `Test-HookVersion` | Lexicographic `YYYY.MM.DD` compare of the hook's stamped `HOOK_VERSION` against `githooks/.min-version` (or `.githooks/.min-version`). Warns, never blocks — blocking would fail exactly the pull that fixes it. |
| `Test-ShouldSkipHook` | Evaluates every bypass flag, including the per-hook names derived from the hook name. |
| `Test-StagedBinarySize` | Rejects staged files over `CIMIAN_MAX_FILE_SIZE_MB` outside `CIMIAN_ALLOW_BINARY_PATHS`. |
| `Add-WorktreeCacheLink` | In a linked worktree, creates NTFS junctions for `CIMIAN_WORKTREE_LINK_PATHS` back to the primary worktree. Never clobbers an existing real directory. |
| `Test-PathIsReparsePoint` | Detects a junction or symlink — the basis of every "do not delete through the link" guard. |
| `Get-CimianDeploymentRoot` | Resolves `<repo root>\deployment`. |
| `Test-CimianDeployment` | A directory is only trusted as an authoritative deployment if it has `pkgsinfo/`, `catalogs/`, and at least `CIMIAN_MIN_PKGSINFO_FOR_VALID` pkgsinfo files. |
| `Lock-Hook` / `Unlock-Hook` | An exclusive lock directory under the primary git dir's `logs/`, so worktrees share one lock. A lock whose stored PID is dead — or whose PID file is empty — is stolen rather than waited on. |

The current floor shipped in this repo is `2026.06.25`, and every hook stamps the same
version. When you change hook behaviour admins must have, bump `.min-version` and each
hook's `HOOK_VERSION` in the same commit.

## Bypassing a hook

Sometimes you need the commit to land anyway. All of these are read as the literal string
`1`, and all of them skip silently.

| Variable | Effect |
|----------|--------|
| `GIT_NO_VERIFY=1` | Git's own broad bypass — skips every hook |
| `SKIP_CIMIAN_HOOKS=1` | Skips every Cimian hook |
| `DISABLE_CUSTOM_HOOKS=1` | Kill switch, same effect |
| `SKIP_PRE_COMMIT=1` | Skips only `pre-commit` |
| `SKIP_PRE_PUSH=1` | Skips only `pre-push` |
| `SKIP_POST_MERGE=1` | Skips only `post-merge` |
| `SKIP_POST_REWRITE=1` | Skips only `post-rewrite` |
| `SKIP_POST_CHECKOUT=1` | Skips only `post-checkout` |
| `SKIP_CIMIAN_POST_MERGE=1` | Same, with the Cimian prefix |

The per-hook names are derived from the hook name at runtime — `SKIP_<HOOKNAME>` and
`SKIP_CIMIAN_<HOOKNAME>` with dashes replaced by underscores — so any current or future hook
follows the pattern.

Bypassing one commit, without changing your environment:

```powershell
$env:SKIP_PRE_COMMIT='1'; git commit -m "wip"; Remove-Item Env:SKIP_PRE_COMMIT
```

Two cautions. First, `git commit --no-verify` bypasses `pre-commit` too, but neither it nor
`SKIP_PRE_COMMIT` stops `pre-push` from re-validating — the push will still block on a real
problem, which is usually what you want. Second, skipping `pre-push` on `main` means storage
never receives your packages, so clients will fail to download an item whose pkgsinfo they
can see. Prefer fixing the pkgsinfo over skipping the hook.

## Running a hook manually

Every hook is an ordinary script. This is the supported way to force a full package sync
after a long absence:

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --sync
```

Preview a push-side sync without writing anything:

```powershell
pwsh -NoProfile -File githooks/azure/pre-push.ps1 --dry-run
```

Fetch one specific package:

```powershell
pwsh -NoProfile -File githooks/azure/post-merge.ps1 --path apps/utilities/ExampleApp-2026.03.11.msi
```

## Azure and AWS: the differences that matter

| Aspect | Azure | AWS |
|--------|-------|-----|
| Transport | `azcopy copy` / `azcopy sync` / `azcopy remove` | `aws s3 cp` / `aws s3 sync` / `aws s3 rm` |
| Auth check | `az account show`, then a storage token probe; `AZCOPY_AUTO_LOGIN_TYPE=AZCLI` | `aws sts get-caller-identity` |
| Batched download | one call with `--list-of-files` | one `aws s3 cp` per file |
| Delete-sync flags | `--delete-destination=true --put-md5 --compare-hash=MD5` | `--delete` |
| Stale-upstream detection in `pre-commit` | present | not implemented in the AWS variant |

Aside from that last row, the guard rails are identical.
