# Adopting This Model

A step-by-step for a team standing this up from scratch — typically from a shared admin box
and a file share, with several people making changes by hand and nothing reviewing anything.

Work through it in order. Each step is verifiable before you commit to the next.

## 0. Decide the shape

Three decisions to make before you type anything.

**Which cloud.** Azure Blob + Front Door, or S3 + CloudFront. Everything in this repo exists
in both forms; you will use one consistently. If you have no preference, pick the one your
identity platform already lives in — the pipelines authenticate against it.

**Which CI.** Azure DevOps pipelines or GitHub Actions. Both forms of every pipeline ship
here. The catalog build must run on a Windows agent either way.

**Whether the MDM is a pipe.** The full model puts one signed bootstrapper in the MDM and
nothing else. You can adopt the repo half without that — Cimian will happily converge
machines you have installed by other means — but the bootstrap pipeline is what makes a wipe
reproducible.

## 1. Create the repo

One Git repo, private, holding the deployment tree:

```text
your-cimian-repo/
└─ deployment/
   ├─ pkgsinfo/
   ├─ manifests/
   ├─ catalogs/
   ├─ pkgs/
   └─ icons/
```

Write the `.gitignore` first, before anything large gets committed:

```text
deployment/catalogs/
deployment/pkgs/
deployment/icons/
*.pfx
*.cer
*.env
*.env.*
```

Then copy the hooks and pipelines from this samples repo into the new one:

```sh
cp -r cimian-gitops/githooks your-cimian-repo/githooks
cp -r cimian-gitops/pipelines your-cimian-repo/pipelines
```

Commit that skeleton. It is the last commit that will not be validated.

## 2. Stand up storage and the CDN

Create the storage account and container (or the bucket), and put a CDN in front of it. The
public shape a client needs is:

```text
https://cimian.example.com/deployment/catalogs/<Name>.yaml
https://cimian.example.com/deployment/manifests/<Name>.yaml
https://cimian.example.com/deployment/pkgs/<location>
https://cimian.example.com/deployment/icons/<icon>
```

So `software_repo_url` becomes `https://cimian.example.com/deployment`.

Decide now whether the origin is public or private. A private origin with authentication at
the edge is the safer default, and it means an anonymous request against the origin
returning 404 is *expected* rather than a symptom. Whatever you choose, write it down —
"anonymous probe returns 404" is a false alarm that costs a whole afternoon the first time.

If you manage infrastructure as code, declare all of this — storage, CDN, rules, role
assignments — in Terraform or your equivalent rather than clicking it up. The pipelines
assume the resources exist; they do not create them.

## 3. Install the toolchain on admin workstations

Each admin who will commit needs:

```powershell
winget install Microsoft.PowerShell
winget install Microsoft.Azure.AZCopy.10
```

Plus the Azure CLI (or AWS CLI v2), Python 3 with PyYAML, and the Cimian tools —
`makecatalogs`, `cimipkg`, `repoclean` — from the
[cimian releases](https://github.com/windowsadmins/cimian/releases). Verify:

```powershell
Get-Command pwsh, sh, makecatalogs, azcopy, az, python
```

Install PyYAML if the linter is to work at all:

```powershell
python -m pip install pyyaml
```

Without it the linter prints a notice and exits 0 — commits are not blocked, but nothing is
checked either.

## 4. Enable the hooks, per clone

```sh
git config core.hooksPath githooks/azure
```

And set the storage variables at user scope:

```powershell
[Environment]::SetEnvironmentVariable('CIMIAN_STORAGE_ACCOUNT','yourstorageaccount','User')
[Environment]::SetEnvironmentVariable('CIMIAN_CONTAINER','cimian','User')
```

Open a new shell so the variables are visible, then confirm the hook fires:

```sh
git commit --allow-empty -m "hook smoke test"
```

You should see `Running makecatalogs to validate pkgsinfo...` and a clean result.

### A note on the floor

`CIMIAN_MIN_PKGSINFO_FOR_VALID` defaults to 50: below that count, destructive operations
refuse to run because a small pkgsinfo set is indistinguishable from a broken checkout. A
repo that is genuinely starting out has fewer than 50 packages, so orphan cleanup will
politely decline for a while. That is correct behaviour — leave the floor alone rather than
lowering it to make the message go away, and let the repo grow into it.

## 5. Import the first packages

Build a package with `cimipkg`, put the installer under `deployment/pkgs/`, and author its
pkgsinfo under `deployment/pkgsinfo/`. Start with something low-stakes and well understood.

```yaml
name: ExampleApp
display_name: Example App
version: 2026.03.11
catalogs:
  - Development
supported_architectures:
  - x64
installer:
  type: msi
  location: apps/utilities/ExampleApp-2026.03.11.msi
unattended_install: true
restart_action: None
```

Commit it. The hooks will lint it, run `makecatalogs`, and confirm the installer exists. Push
to a branch first — branch pushes never touch storage, so this is a free rehearsal.

Do this for a dozen or so packages before automating anything. The point is to find out what
your packages actually need, not to migrate the whole catalog on day one.

## 6. Author the manifests

Start with a hierarchy of two: a core manifest every machine includes, and one per
population.

```yaml
name: CoreManifest
catalogs:
  - Production
managed_installs:
  - CimianClient
  - CorporateRootCertificates
```

```yaml
name: Assigned
catalogs:
  - Production
included_manifests:
  - CoreManifest
managed_installs:
  - MicrosoftOffice
optional_installs:
  - Slack
```

A machine's `client_identifier` selects its manifest, so name manifests after the populations
you actually manage, not after individual machines.

## 7. Wire up CI

Copy the appropriate `push-to-production-*.yml` into your CI system and replace the variables
block. Then, before the first real run, do three things the sample leaves to you:

1. **Pin the `makecatalogs` tag** instead of `latest`.
2. **Add a catalog sanity gate** between the build and the sync, so a build that produces
   nothing cannot delete production (there is a ready-made snippet on [Pipelines](Pipelines)).
3. **Grant only what is needed** — write and delete on the container prefix, purge on the
   endpoint, nothing wider.

Run it once against a scratch container and diff the result against your local
`deployment/catalogs/` before pointing it at production.

## 8. Configure a pilot client

On a test machine, set `%ProgramData%\ManagedInstalls\Config.yaml`:

```yaml
software_repo_url: https://cimian.example.com/deployment
client_identifier: Bootstrap
force_basic_auth: false
default_arch: x64
default_catalog: Testing
```

The same values can be set from `HKLM\SOFTWARE\Cimian\Config` or delivered by Intune CSP,
which is usually what you want at scale — machine configuration is configuration, and it
belongs in code too.

Run a check, and read the log. If the machine sees its manifest and its catalog, the loop is
closed.

## 9. Add the bootstrap pipeline

Once the repo is the source of truth for software, make enrolment reproducible. Copy
`bootstrap-to-intune.yml`, populate the variables, and run the `Build` stage alone first to
confirm signing works before anything reaches Intune.

The three prerequisites:

- A code-signing certificate stored base64-encoded as a Key Vault secret (or a GitHub secret,
  for the Actions form).
- A `management.json` at `provisioning/public/management.json` in the checkout, listing only
  the payloads that must land before the desktop appears.
- An identity with `DeviceManagementApps.ReadWrite.All` on Microsoft Graph, and a single
  Entra device group to assign to.

Remember what this pipeline does on every run: it **deletes** any existing `win32LobApp`
whose `displayName` matches, then creates a new one. It is the single source of truth for
that app. Do not hand-edit the app in the Intune console and expect the edit to survive.

## 10. Establish the working agreements

The technology is the easy half. What makes this stick:

- **`main` is protected.** Changes arrive by pull request, and a second person approves.
- **Branch first, always.** Branch pushes have no storage side effects, which makes them
  genuinely free.
- **Promotion is a pull request.** `Development` → `Testing` → `Staging` → `Production`, one
  merge per step, each with a name against it.
- **Nobody edits storage by hand.** If the container and the repo disagree, the repo wins and
  the fix is a commit.
- **Bypassing a hook is a decision, not a habit.** `SKIP_CIMIAN_HOOKS=1` exists for the day
  you need it. If it is in someone's profile, the guard rails are gone.
- **The pin gets reviewed.** Whenever you adopt a new pkgsinfo field, check that the pinned
  `makecatalogs` understands it.

## 11. Retire the old way

Only when the new path is proven end to end:

1. Make the file share read-only.
2. Redirect clients to the CDN via config, not by touching machines.
3. Delete the shared admin account. Per-admin clones and per-admin credentials are half the
   value of this model — an audit trail with a name on it.

Keep the share around, read-only, for one full promotion cycle. Then archive it.

## Checklist

- [ ] `.gitignore` excludes `catalogs/`, `pkgs/`, `icons/` and all secret material
- [ ] Hooks enabled per clone, storage variables set
- [ ] PyYAML installed, so the linter actually runs
- [ ] CI pins the `makecatalogs` version
- [ ] CI has a sanity gate before the delete-sync
- [ ] CDN purge is the last CI step
- [ ] `main` is protected and requires review
- [ ] A pilot manifest and a pilot machine exist and converge
- [ ] The bootstrap pipeline's `Build` stage has been run in isolation
- [ ] Storage, CDN and role assignments are declared as code
