# Troubleshooting

## Deployment: Container App revision times out with ACR 401

**Symptoms:** `ContainerAppOperationError: Operation expired`, no ready revision,
and system logs report an ACR token exchange `401` for managed identity `system`.

**Cause:** Older templates configured ACR authentication before assigning the
app's system identity `AcrPull`. The role assignment depended on app provisioning
completing, but app provisioning waited for registry authentication.

**Fix:** Redeploy using the latest template with the same resource group,
`baseName`, and other parameters. It bootstraps a public hello-world image on port
80 without registry credentials, then assigns `AcrPull`. Keep `kvRecovery=false`
unless the vault is actually soft-deleted. Do not delete healthy resources.
Complete [Deployment](Deployment.md#configure-the-container-app) to set secrets,
switch to the application image, and change ingress to port 3000.

`RunningStatus: Running` or an allocated FQDN alone does not prove that a revision
is healthy. Check revision health and system logs before diagnosing a timeout.

---

## Sign-in works but pages fail: `Required Header authorization is missing`

**Symptoms:** The app starts and you can reach `/sign-in`, but loading the dashboard or
onboarding fails and logs show `Required Header authorization is missing`.

**Cause:** The application authenticates to Cosmos DB with the account key in the `COSMOS_KEY`
environment variable. The ARM template does not set it (the bootstrap placeholder has no database
access), so it must be configured during [Step 3](Deployment.md#configure-the-container-app).
A healthy revision or an allocated FQDN does not prove database access.

**Fix:** Store the Cosmos primary key as a secret and reference it, then confirm at `/admin`:

```bash
CA=ca-ltm
RG=rg-lab-tenant-manager
COSMOS=cosmos-ltm   # deployment output: cosmosAccountName

COSMOS_KEY=$(az cosmosdb keys list -n $COSMOS -g $RG --type keys \
  --query primaryMasterKey -o tsv)
az containerapp secret set -n $CA -g $RG --secrets "cosmos-key=$COSMOS_KEY"
az containerapp update -n $CA -g $RG --set-env-vars "COSMOS_KEY=secretref:cosmos-key"
```

Or re-run `deploy/scripts/configure-containerapp.ps1`, which sets this automatically.

---

## Can't reach the Admin Portal, or every user is treated as admin

**Cause:** The operator signs in at `https://<fqdn>/sign-in` (the root URL redirects
participants to `/redeem`), and the Admin dashboard is `https://<fqdn>/admin`. If
`TENANT_MASTER_ADMIN_EMAILS` is unset, every authenticated user is treated as an admin for
backward compatibility.

**Fix:** Set the allow-list explicitly to your operator sign-in address:

```bash
az containerapp update -n ca-ltm -g rg-lab-tenant-manager \
  --set-env-vars "TENANT_MASTER_ADMIN_EMAILS=admin@yourdomain.com"
```

> The **operator tenant** is where your admins sign in (your own tenant). A **lab tenant** is
> the separate Microsoft 365 tenant you onboard for a workshop or development environments.

---

## `TypeError: Invalid URL` during onboarding callback

**Cause:** `KEY_VAULT_URI` environment variable is not set or is empty.

**Fix:**

```bash
az containerapp show -n ca-ltm -g rg-lab-tenant-manager \
  --query "properties.template.containers[0].env[?contains(name,'KEY_VAULT')]"
```

If missing, set it:

```bash
KV_URI=$(az keyvault show -n <your-kv-name> -g rg-lab-tenant-manager --query properties.vaultUri -o tsv)
az containerapp update -n ca-ltm -g rg-lab-tenant-manager \
  --set-env-vars "KEY_VAULT_URI=$KV_URI"
```

---

## Dataverse not provisioned in Developer environments

**Cause:** Delegated Power Platform token is missing or expired.

**Fix:**
1. Run **Pre-flight checks** on the tenant page — check #4 reports token status.
2. If missing, click **🔄 Re-authorize Delegated Token** and send the URL to the lab tenant Global Admin.
3. Re-run provisioning after the token is refreshed.

> Without the Power Platform delegated token, Developer environments are created without Dataverse.

---

## Credential email returns 403 or is not delivered

**Cause:** `Mail.Send` application permission not granted, wrong sender UPN, or sender mailbox not in the operator tenant.

**Fix:**

1. Verify `Mail.Send` is listed as an **Application** permission (not Delegated):
```bash
az ad app permission list --id $CLIENT_ID --query "[?resourceAppId=='00000003-0000-0000-c000-000000000000'].resourceAccess"
```

2. Confirm admin consent — each row must show a green ✅ in the portal:
```bash
az ad app permission admin-consent --id $CLIENT_ID
```

3. Verify the sender address in `MAIL_SENDER_UPN` is a mailbox that exists in the **operator tenant** (the tenant identified by `OPERATOR_TENANT_ID`).

4. Confirm `OPERATOR_TENANT_ID` is the tenant GUID of the **operator tenant**, not a lab tenant.

---

## Container scales to zero — provisioning jobs are lost

**Cause:** `minReplicas` is set to 0.

**Fix:**

```bash
az containerapp update -n ca-ltm -g rg-lab-tenant-manager --min-replicas 1
```

Verify:

```bash
az containerapp show -n ca-ltm -g rg-lab-tenant-manager \
  --query "properties.template.scale"
```

---

## Pre-flight check #4 fails — delegated token missing

See [Onboarding a Lab Tenant → Re-authorizing an Expired Delegated Token](Onboarding-a-Lab-Tenant.md#re-authorizing-an-expired-delegated-token).

---

## App returns 401 / AADSTS errors on sign-in

**Cause:** `OPERATOR_TENANT_ID` mismatch, or redirect URI not registered.

**Fix:**

1. Verify `OPERATOR_TENANT_ID` matches the tenant where the app registration was created:
```bash
az containerapp show -n ca-ltm -g rg-lab-tenant-manager \
  --query "properties.template.containers[0].env[?name=='OPERATOR_TENANT_ID'].value" -o tsv
```

2. Verify redirect URIs are registered on the app registration:
```bash
az ad app show --id $CLIENT_ID --query web.redirectUris
```

---

## A participant's environment failed

Open **Lab Users** on the tenant page and click **Retry environment** for that user. It reuses the existing account and never creates duplicates. Don't rerun the setup wizard on a live tenant.

---

## Lab - Admin or Lab - Target is missing or failed

Click **Retry Lab - Admin / Lab - Target environments** on the tenant page. The *Tenant-level environments* panel shows each step and its error.

---

## Developer environment creation fails outside the US

**Cause:** an older deployment lacks the PAC macro-region setting, or its region settings were overridden.

New deployments select `powerPlatformGeography` once and the template automatically sets both region
variables — see [Deployment](Deployment.md). Check that the Container App has the corresponding
`PP_DEFAULT_REGION` and `PP_PAC_MACRO_REGION`. Image-only updates preserve existing settings and do
not retrofit missing configuration on older deployments. EU Data Boundary requires `eu-efta`;
`europe-uk` and `emea` are broader boundaries.

---

## Maker portal: member can't sign in

**Cause:** the redirect URI `https://<fqdn>/api/auth/callback/tenant-maker` is missing from the app registration.

**Fix:** add it together with all other redirect URIs — see [App Registration](App-Registration).

---

## Maker portal: member can't create an environment

Open **Participants & development → Preview** and check that the member is in the security group, has the required licenses, and that the per-member and per-tenant quotas aren't exhausted.

---

## Development environments stay queued

**Cause:** the development worker isn't running.

**Fix:**

```bash
az containerapp update -n ca-ltm -g rg-lab-tenant-manager --set-env-vars DEVELOPMENT_WORKER_ENABLED=true
```

Keep `minReplicas` at 1.

---

## Removing a development tenant returns 409

Delete all development environments on **Participants & development** first, then remove the tenant.

---

## Deployment: Key Vault `BadRequest: enablePurgeProtection cannot be set to false`

**Cause:** Azure Key Vault does not permit explicitly setting `enablePurgeProtection: false` if purge protection was already enabled on an existing/recovering vault, or if your Azure subscription has an Azure Policy requiring purge protection.

**Fix:** Ensure you are using the latest template from the repository (`main` branch), which omits `enablePurgeProtection: false` and lets Azure handle purge protection according to your subscription policies.

---

## Deployment: Key Vault `SoftDeletedVaultDoesNotExist`

**Cause:** You set the template parameter `kvRecovery` to `true`, but no soft-deleted Key Vault exists with that name (for example on a clean, first-time deployment).

**Fix:**
- Leave `kvRecovery` set to `false` (default) for initial deployments.
- Only set `kvRecovery` to `true` when re-deploying to the same subscription and resource group using a `baseName` whose Key Vault was previously created and subsequently deleted (in soft-delete state).

---

## Prerequisite Script: `SSLCertVerificationError` during CLI/Bicep operations

**Cause:** When operating behind a corporate proxy, VPN, or SSL-inspection appliance, Python or Azure CLI may fail to verify intermediate certificates for Microsoft download endpoints (e.g., `aka.ms`).

**Fix:**
- Note that Bicep is **not** required for deploying with the "Deploy to Azure" button or `deploy/azuredeploy.json` (ARM template).
- If needed in your shell, export your organization's root CA certificate or point Python/Requests to your bundle:
  ```powershell
  $env:REQUESTS_CA_BUNDLE = "C:\path\to\corporate-ca-bundle.crt"
  ```


## Viewing Container App Logs

```bash
# Stream live logs
az containerapp logs show -n ca-ltm -g rg-lab-tenant-manager --follow

# Last 100 lines
az containerapp logs show -n ca-ltm -g rg-lab-tenant-manager --tail 100
```

---

## Checking the Current Image Version

```bash
az containerapp show -n ca-ltm -g rg-lab-tenant-manager \
  --query "properties.template.containers[0].image" -o tsv
```
