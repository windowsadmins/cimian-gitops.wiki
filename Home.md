# cimian-gitops

Samples for running [Cimian](https://github.com/windowsadmins/cimian) — the Windows-native
managed-software tool modelled on [Munki](https://github.com/munki/munki) — entirely from
Git: hooks, CI/CD pipelines, commit-driven caching servers, and a client preflight package.

This is the Windows companion to
[munki-gitops](https://github.com/rodchristiansen/munki-gitops). The two repos mirror each
other deliberately, so a shop running both a Mac fleet and a Windows fleet operates one
mental model: **the repo is the fleet**. A commit is a change request, a pull request is a
change review, and a merge to `main` is the deployment.

Every sample ships twice — once against **Azure** (Azure DevOps, Azure Blob Storage,
Azure Front Door, Service Bus) and once against **AWS** (GitHub Actions, S3, CloudFront,
SQS). The hook names, flags, environment variables and guard rails are identical; only the
storage verb differs (`azcopy` vs `aws s3`).

## The one-paragraph pitch

The MDM does exactly one job: deliver a single signed bootstrapper to a freshly-enrolled
device during the Enrollment Status Page. It never sees the application catalog. Everything
after that first boot — the real software stack, its configuration, its patch state — is
Cimian converging the machine against a Git repository. New app, new version, new config?
That is a commit and a pull request; the MDM is untouched. See
[The GitOps Model](The-GitOps-Model).

## What is in the repo

| Path | What it is |
|------|------------|
| `githooks/azure/`, `githooks/aws/` | PowerShell git hooks: validate pkgsinfo on commit, download referenced packages on pull, sync the repo to cloud storage on push. Opt in per clone. |
| `githooks/lib/` | `common.ps1` (version check, worktree linker, size guard, lock), `pkgsinfo-lint.py` (structural validator), `resolve-superseded-pkgsinfo.py` (repoclean fallout resolver). |
| `githooks/.min-version` | The floor every hook compares its own stamped version against. |
| `pipelines/azure/` | Azure DevOps pipelines: `push-to-production-azure.yml`, `push-to-production-aws.yml`, `bootstrap-to-intune.yml`. |
| `pipelines/github/` | The same three as GitHub Actions workflows. |
| `preflight/cimian/` | A `cimipkg` sample that installs a Cimian client preflight script and locks its ACL. |
| `local-caching/` | Service Bus / SQS commit-listener packages that keep on-prem caching servers in step with the repo. |

Nothing in the repo is org-specific. Every storage account, bucket, vault, tenant, group,
service connection and endpoint is a placeholder to be replaced.

## Quick start

Clone your own Cimian repo and opt into the hooks for the cloud you run. Git does not use
`githooks/` by default, so this is a per-clone decision:

```sh
git config core.hooksPath githooks/azure
```

Or, on S3:

```sh
git config core.hooksPath githooks/aws
```

Point the hooks at your storage. These are user-scope environment variables; nothing is
baked into the repo:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_STORAGE_ACCOUNT','yourstorageaccount','User')
[Environment]::SetEnvironmentVariable('CIMIAN_CONTAINER','cimian','User')
```

Confirm the toolchain the hooks shell out to is present:

```powershell
Get-Command pwsh, makecatalogs, azcopy, az, python
```

From here, a normal working day is `git pull` (packages arrive), edit a pkgsinfo,
`git commit` (validated), `git push` (synced). Read
[Adopting This Model](Adopting-This-Model) for the full stand-up.

## Contents

| Page | What it covers |
|------|----------------|
| [The GitOps Model](The-GitOps-Model) | What lives in Git, what is generated, what is published, and where the MDM fits. |
| [Repository Layout](Repository-Layout) | `deployment/{pkgsinfo,manifests,catalogs,pkgs,icons}` and which of those must be gitignored. |
| [Git Hooks](Git-Hooks) | Every hook, what it enforces, how to install it, how to bypass one deliberately. |
| [Preflight Checks](Preflight-Checks) | Every validation performed before a commit or push lands, its failure text, and its fix. |
| [Pipelines](Pipelines) | Each pipeline stage, trigger, inputs, outputs, and the credentials it needs. |
| [Promotion and Catalogs](Promotion-And-Catalogs) | Development → Testing → Staging → Production, and how `makecatalogs` builds the files clients read. |
| [Local Caching](Local-Caching) | The commit-listener packages and the HTTP caching fast path. |
| [Adopting This Model](Adopting-This-Model) | Step-by-step for a team starting from a file share. |
| [Coming From munki-gitops](Coming-From-munki-gitops) | Everything that differs when you already run the Mac side. |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix, including the silent failure modes. |
| [FAQ](FAQ) | The questions a Munki admin asks in the first week. |

## Related projects

- [cimian](https://github.com/windowsadmins/cimian) — the client, `makecatalogs`,
  `cimipkg`, `repoclean`, `manifestutil` and friends.
- [cimian-pkg](https://github.com/windowsadmins/cimian-pkg) — the package builder.
- [munki-gitops](https://github.com/rodchristiansen/munki-gitops) — the macOS original.
