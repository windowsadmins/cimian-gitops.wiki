# Pipelines

Three pipelines, each shipped twice — once as an Azure DevOps YAML pipeline under
`pipelines/azure/`, once as a GitHub Actions workflow under `pipelines/github/`.

| File | What it does | Trigger |
|------|--------------|---------|
| `push-to-production-azure.yml` | Rebuild catalogs, mirror metadata to Azure Blob, purge Front Door | Commit on `main` touching `deployment/**` |
| `push-to-production-aws.yml` | Rebuild catalogs, mirror metadata to S3, invalidate CloudFront | Commit on `main` touching `deployment/**` |
| `bootstrap-to-intune.yml` | Build, sign and publish the BootstrapMate Win32 LOB to Intune | Manual / scheduled |

Every account name, bucket, vault, endpoint, service connection, tenant and group in these
files is a placeholder. Nothing runs until you replace the variables block.

## push-to-production — the catalog pipeline

This is the pipeline that makes a merge real. It is the Cimian companion to munki-gitops'
pipeline of the same name.

### Trigger

Azure DevOps:

```yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - /deployment/**
```

GitHub Actions:

```yaml
on:
  push:
    branches: [main]
    paths:   ['deployment/**']
```

A commit that only touches hooks, pipelines or documentation does not rebuild catalogs.

### Agent

Both forms run on a **Windows** agent (`vmImage: windows-latest` / `runs-on: windows-latest`),
including the AWS variant. That is not incidental: `makecatalogs` is a Windows binary from
the Cimian release, so the catalog build has to happen on Windows regardless of which cloud
holds the bucket. Substitute your own Windows pool name if you use self-hosted agents.

### Steps

**1. Checkout, sparse.**

```yaml
- pwsh: |
    git sparse-checkout init --cone
    git sparse-checkout set deployment pipelines
```

Only `deployment` and `pipelines` are materialised. The Azure DevOps form uses
`clean: true` and `persistCredentials: true`.

**2. Install `makecatalogs`.** The binary is fetched from the public Cimian release:

```powershell
$url = "https://github.com/windowsadmins/cimian/releases/latest/download/makecatalogs.exe"
Invoke-WebRequest -Uri $url -OutFile "$(MAKECATALOGS_PATH)" -UseBasicParsing
```

The sample sets `$tag = 'latest'` and resolves `latest/download` or `download/$tag`. **Pin
the tag.** A pipeline that silently picks up a new `makecatalogs` on an unrelated day is a
pipeline whose output can change without a commit — see
[Stale or floating tool version](#stale-or-floating-tool-version). If you publish
`makecatalogs` to an internal feed instead, swap this step for the equivalent artifact
download.

**3. Run `makecatalogs`**, failing the job on a non-zero exit:

```powershell
& "$(MAKECATALOGS_PATH)" "$(Build.SourcesDirectory)$(REPO_PATH)"
if ($LASTEXITCODE -ne 0) { throw "makecatalogs failed ($LASTEXITCODE)" }
```

`REPO_PATH` is `/deployment`. This is the step that regenerates `deployment/catalogs/` — the
catalogs are never taken from the checkout.

**4. Sanitise `/pkgs`.** Partial or chunked upload fragments are deleted so only finished
artefacts can reach storage:

```powershell
Get-ChildItem "$(Build.SourcesDirectory)/deployment/pkgs" -Recurse -File `
  -Include '*.nupkg.*','*.msi.*','*.exe.*' -ErrorAction SilentlyContinue |
  Remove-Item -Force
```

**5. Sync metadata.** Azure, three directories, delete-destination on:

```powershell
foreach ($d in 'catalogs','manifests','pkgsinfo') {
  azcopy sync `
    "$(Build.SourcesDirectory)/deployment/$d" `
    "$(AZ_STORAGE_URL)/deployment/$d$(AZ_SAS)" `
    --recursive --delete-destination=true
}
```

AWS, the same three via `aws s3 sync ... --delete` (the Azure DevOps form uses the `AWSCLI@1`
task once per directory).

Note what is *not* here: `deployment/pkgs`. Package payloads reach storage out of band — in
practice from the `pre-push` hook on an admin workstation. This pipeline ships the metadata
`managedsoftwareupdate` reads.

**6. Purge the edge.** Azure Front Door:

```powershell
az afd endpoint purge `
  --resource-group '<resource-group>' `
  --profile-name '<frontdoor-profile>' `
  --endpoint-name '$(FDO_ENDPOINT_NAME)' `
  --content-paths '/*'
```

CloudFront:

```powershell
aws cloudfront create-invalidation --distribution-id "$env:DIST_ID" --paths "/*"
```

Without this step clients keep reading the previous catalog until the edge TTL expires, and
you get the classic "I merged it an hour ago and nothing has changed" report.

### Inputs and outputs

| | |
|---|---|
| **Input** | `deployment/pkgsinfo/**`, `deployment/manifests/**` from the commit |
| **Generated in-flight** | `deployment/catalogs/*.yaml` |
| **Output** | `catalogs`, `manifests`, `pkgsinfo` mirrored to Blob or S3; edge cache purged |
| **Not touched** | `deployment/pkgs`, `deployment/icons` |

### Credentials and permissions

Azure DevOps, Azure backend:

| Item | Purpose |
|------|---------|
| Variable group (`cimian-repo-secrets` in the sample) | Holds the SAS token and connection identifiers |
| `azureServiceConnection` | An ARM service connection with rights to the storage account and the Front Door profile |
| `AZ_STORAGE_URL` + `AZ_SAS` | Container URL and a SAS with write and delete on the container |
| Front Door | `Microsoft.Cdn/profiles/afdEndpoints/purge/action` on the endpoint |

Azure DevOps, AWS backend: an `AWS Credentials` service connection (rename it to yours) whose
principal can `s3:PutObject`, `s3:DeleteObject` and `s3:ListBucket` on the bucket prefix, plus
`cloudfront:CreateInvalidation` on the distribution. The sample hard-codes region names in
the task inputs; parameterise them.

GitHub Actions, Azure backend, expects these repository secrets: `AZ_STORAGE_URL`,
`AZ_SAS_TOKEN`, `FD_ENDPOINT`, `FD_PROFILE`, `FD_RESOURCE_GROUP`, `AZ_SUB`, `AZ_CLIENT_ID`,
`AZ_TENANT_ID`, `AZ_CLIENT_SECRET`. The workflow logs in with `azure/login@v2` using a
client-credentials JSON blob. Prefer OIDC federated credentials over a long-lived client
secret if your tenant allows it.

GitHub Actions, AWS backend, expects `S3_BUCKET`, `CLOUDFRONT_DIST`, `AWS_REGION`,
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, wired through
`aws-actions/configure-aws-credentials@v4`. The same OIDC preference applies.

## bootstrap-to-intune — the pipe pipeline

The centrepiece. It builds and publishes the *only* artefact the MDM ever ships: a signed
BootstrapMate MSI, wrapped as a Win32 LOB app and assigned to one device group.

### Trigger and parameters

```yaml
trigger: none
```

Release-style: run it manually or from a schedule, never on push. The GitHub form is
`workflow_dispatch` only.

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `stages` | `Full` | One of `Full`, `Build`, `Publish`, `Deploy` |
| `bootstrapMateTag` | `latest` | BootstrapMate release tag to fetch |
| `assignmentGroupId` | placeholder | Entra group object ID to assign the app to |

Each stage is guarded by a template expression, so `Build` alone skips `Publish` and
`Deploy`, and so on.

### Stage 1 — PrepareAgent

Imports the code-signing certificate from Key Vault onto the agent. The certificate is stored
as a base64-encoded PFX in a Key Vault **secret**:

```powershell
$b64 = az keyvault secret show --vault-name '$(signingKeyVault)' --name '$(signingCertName)' --query 'value' -o tsv
$pfx = [IO.Path]::GetTempFileName() + '.pfx'
[IO.File]::WriteAllBytes($pfx, [Convert]::FromBase64String($b64))
$cert = Import-PfxCertificate -FilePath $pfx -CertStoreLocation Cert:\CurrentUser\My
Remove-Item $pfx -Force
```

The thumbprint is published as an output variable that the Build stage consumes via
`stageDependencies`. The stage then verifies `signtool.exe` and `dotnet` are on the agent.

**Needs:** Key Vault `secrets/get` for the service connection's principal.

### Stage 2 — Build

Depends on `PrepareAgent`.

1. Fetch `BootstrapMate-x64.msi` from the public
   `github.com/bootstrapmate/windows` release for the requested tag. No auth needed.
2. Re-sign it with the org certificate so it chains to your enterprise root:

```powershell
& signtool.exe sign /sha1 $thumb /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /q $msi
```

3. Wrap it into an `.intunewin` with Microsoft's content prep tool:

```powershell
& $tool -c $src -s "$src/BootstrapMate-x64.msi" -o $src -q
```

4. Publish the MSI and `.intunewin` as pipeline artifact `bootstrapmate-intune`.

x64 only — a Win32 LOB app is x64 here by design.

### Stage 3 — Publish

Independent of Build (`dependsOn: []`). It uploads `management.json` and purges the edge:

```powershell
az storage blob upload `
  --account-name '$(storageAccount)' `
  --container-name '$(bootstrapContainer)' `
  --name 'management.json' `
  --file $manifest `
  --content-type 'application/json' `
  --overwrite true `
  --auth-mode login
```

Then `az afd endpoint purge --content-paths '/bootstrap/*'`. The AWS form does the same with
`aws s3 cp` to `s3://<bucket>/bootstrap/management.json` and a CloudFront invalidation of
`/bootstrap/*`.

The manifest is read from `provisioning/public/management.json` in the checkout and the step
throws if it is absent. Keep it small — it lists only the payloads that must land before the
desktop appears.

**Needs:** Storage Blob Data Contributor (the upload uses `--auth-mode login`, not a key)
and CDN purge rights.

### Stage 4 — Deploy

Depends on Build. Downloads the artifact and drives Microsoft Graph
(`https://graph.microsoft.com/beta` — several Win32 LOB fields require beta).

1. **Delete any prior `win32LobApp` with the same `displayName`.** The pipeline is the single
   source of truth: it replaces, it never stacks.
2. **Read the `.intunewin`.** It is a ZIP;
   `IntuneWinPackage/Metadata/Detection.xml` carries the MSI product code, the unencrypted
   size and the encryption info, and `IntuneWinPackage/Contents/IntunePackage.intunewin` is
   the encrypted payload.
3. **Create the app shell.** The body mirrors what the community `IntuneWin32App` module
   posts, because Graph rejects the call with an opaque "detectionRules schema" error when
   peer fields are missing. Detection is a `win32LobAppProductCodeDetection` rule on the MSI
   product code; `installExperience` is `runAsAccount: system`,
   `deviceRestartBehavior: suppress`, `maxRunTimeInMinutes: 60`; return codes map 0 and 1707
   to success, 3010 to soft reboot, 1641 to hard reboot, 1618 to retry.
4. **Content upload.** Create a content version, register the file, poll until
   `uploadState` is `azureStorageUriRequestSuccess` (10-minute deadline) to obtain the Azure
   Storage SAS URL, block-blob upload the payload in 6 MB chunks, PUT the block list, then
   POST `commit` with `fileEncryptionInfo` and poll for `commitFileSuccess` (20-minute
   deadline).
5. **PATCH `committedContentVersion`** so the app points at the content just committed.
6. **Assign** to one group with `intent: required`, `notifications: hideAll`,
   `deliveryOptimizationPriority: foreground`.

One implementation detail worth keeping if you adapt the script: the chunk body is encoded
`iso-8859-1`, which round-trips raw bytes 1:1, so the binary payload survives
`Invoke-WebRequest`'s string body intact.

**Needs:** an identity with `DeviceManagementApps.ReadWrite.All` on Microsoft Graph. The
Azure DevOps form takes a Graph token from the service connection
(`az account get-access-token --resource https://graph.microsoft.com`); the GitHub form uses
a client-credentials grant against an app registration
(`GRAPH_CLIENT_ID`, `GRAPH_CLIENT_SECRET`, `TENANT_ID`).

### GitHub form: a deliberate gap

`pipelines/github/bootstrap-to-intune.yml` shows the Build job and the S3 manifest publish in
full, but the ~150-line Graph content-upload flow is **not** duplicated — the file carries a
`TODO` pointing at the Azure file's Deploy stage steps 4–9, which are identical regardless of
where the manifest is hosted. Copy them across before using the GitHub form end to end.

There is no "AWS Intune". The Win32 LOB always goes up through Microsoft Graph; the only
thing the AWS variant changes is where `management.json` lives.

## Failure modes worth designing around

### Stale or floating tool version

The sample fetches `makecatalogs` from `latest`. Two failure shapes follow. Left floating, a
new release changes catalog output with no commit to blame. Pinned and then forgotten, the
pipeline keeps building with a `makecatalogs` that predates a pkgsinfo field you have started
using, and that field never reaches the catalog — the pkgsinfo is correct, the client just
never sees the key. Pin the tag *and* review the pin when you adopt a new pkgsinfo field.

### A catalog build that produces nothing

`makecatalogs` deletes any catalog file in `deployment/catalogs/` whose name no longer
appears in a pkgsinfo (`Removed stale catalog ...`). Point it at a repo path where
`pkgsinfo/` is empty — a broken sparse-checkout filter, a wrong `REPO_PATH` — and it writes
an empty `All.yaml`, deletes `Production.yaml` and everything else, and exits 0. The sync
step then faithfully mirrors that emptiness with `--delete-destination=true`, and the whole
fleet reads an empty catalog.

Guard it. A step between build and sync that fails when the catalog count or byte size
collapses costs nothing:

```powershell
$all = "$(Build.SourcesDirectory)/deployment/catalogs/All.yaml"
$count = (Get-ChildItem "$(Build.SourcesDirectory)/deployment/catalogs" -Filter *.yaml).Count
if (-not (Test-Path $all) -or (Get-Item $all).Length -lt 1024 -or $count -lt 2) {
  throw "Catalog build produced suspiciously little output ($count files) — refusing to sync."
}
```

### A merge strategy that drops a trigger token

The catalog pipeline triggers on paths, which survives any merge strategy. Downstream
automation that greps commit messages for a token does not: a squash merge replaces the
individual commit messages with the pull-request title, and a token that lived in a commit
body disappears. If you add such a pipeline, either configure the merge commit message
explicitly on the branch policy, or trigger on paths and tags instead of on message content.

### Generated artefacts committed by accident

If `deployment/catalogs/` is tracked, the pipeline's freshly-generated catalogs differ from
the checkout every run, producing perpetual dirty-tree noise and — worse — a chance that a
stale committed catalog is the one that reaches the CDN. Keep catalogs, pkgs and icons
gitignored; see [Repository Layout](Repository-Layout).

### Sync before validate

The catalog build and the mirror are separate steps, and only the build has a `throw`. If you
reorder them, or add a sync that runs on failure, you can publish a catalog set that the
build already declared invalid. Keep the `if ($LASTEXITCODE -ne 0) { throw ... }` immediately
after `makecatalogs`.

## Adapting the samples

- Replace every `<placeholder>` in the variables block, including `publisher` in the Graph
  app body.
- Replace `vmImage: windows-latest` with your own Windows pool if you run self-hosted agents.
- Rename the variable group and the service connections to your own.
- Parameterise the hard-coded AWS region names in the `AWSCLI@1` task inputs.
- Pin `bootstrapMateTag` and the `makecatalogs` tag for production runs.
- Prefer workload identity federation / OIDC over stored client secrets and long-lived
  access keys.
