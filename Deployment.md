# Deployment

## Prerequisites

- Azure CLI ≥ 2.60
- Azure subscription (Contributor on target resource group)
- Completed [App Registration](App-Registration.md) — you need `clientId` and `clientSecret`
- Your Entra ID Object ID:

```bash
az ad signed-in-user show --query id -o tsv
```

## Option A — Deploy to Azure Button

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fholgerimbery%2Flab-tenantmanager%2Fmain%2Fdeploy%2Fazuredeploy.json)
> ⚠️ Before deploying, complete the required setup in the main README: [Prerequisites](https://github.com/holgerimbery/lab-tenantmanager#prerequisites) and [Step 1 — App Registration](https://github.com/holgerimbery/lab-tenantmanager#step-1--app-registration).

The portal wizard will ask for:
- **Subscription** and **Resource Group** (create new or use existing)
- **baseName** — 3–16 lowercase alphanumeric characters, prefix for all resource names
- **location** — Azure region (defaults to resource group location)
- **kvAdminObjectId** — your Entra ID Object ID (from the command above)
- **powerPlatformGeography** — required approved Power Platform residency boundary; independent of Azure location

Choose the geography once; the template automatically configures `PP_DEFAULT_REGION` and
`PP_PAC_MACRO_REGION`. No manual Container App region setting is needed.

| Geography | PAC boundary | Legacy BAP default |
|----------|--------------|--------------------|
| `north-america` | United States or Canada | `unitedstates` |
| `the-americas` | North or South America | `unitedstates` |
| `eu-efta` | EU/EFTA (EU Data Boundary) | `europe` |
| `europe-uk` | EU/EFTA or UK; not UK-only or EUDB | `europe` |
| `emea` | Europe, UK, Middle East or Africa | `europe` |
| `asia-pacific` | Asia-Pacific | `australia` |

The BAP default is a legacy location inside the selected boundary, not the exact datacenter PAC
will choose. Australia avoids legacy `asia`, which can include Hong Kong outside the macro-region's
current placement set. See [Microsoft's macro-region guidance](https://learn.microsoft.com/power-platform/admin/macro-regions).
The PAC boundary applies across tenants in this deployment; use separate deployments for different
required boundaries. Existing environments are not moved.

## Option B — Azure CLI

```bash
RESOURCE_GROUP=rg-lab-tenant-manager
LOCATION=northeurope         # change to your preferred region
BASE_NAME=ltm                # 3–16 lowercase alphanumeric
KV_ADMIN_OID=<your-object-id>
PP_GEOGRAPHY=eu-efta         # choose the approved geography from the table above

# Create resource group
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION

# Deploy infrastructure
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-uri https://raw.githubusercontent.com/holgerimbery/lab-tenantmanager/main/deploy/azuredeploy.json \
  --parameters \
      baseName=$BASE_NAME \
      kvAdminObjectId=$KV_ADMIN_OID \
      powerPlatformGeography=$PP_GEOGRAPHY
```

Note the deployment outputs — you will need them in the next step:

```bash
az deployment group show \
  --resource-group $RESOURCE_GROUP \
  --name azuredeploy \
  --query properties.outputs
```

| Output | Description |
|--------|-------------|
| `appUrl` | Container App FQDN — use this as `NEXTAUTH_URL` |
| `containerAppName` | Container App resource name |
| `acrLoginServer` | ACR login server (used by CI/CD) |
| `cosmosAccountName` | Cosmos DB account name |
| `keyVaultName` | Key Vault resource name |

## Resources Created

| Resource | Name pattern | Notes |
|----------|-------------|-------|
| Container App | `ca-<baseName>` | `minReplicas: 1` |
| Container Apps Environment | `cae-<baseName>` | |
| Cosmos DB account | `cosmos-<baseName>-…` | Serverless; container `lab-data`, partition `/tenantId` |
| Key Vault | `kv-<baseName>-…` | Stores `tenant-{tenantId}-refresh-token` secrets |
| Container Registry (ACR) | `acr<baseName>…` | Private; CI pushes image here |

## Configure the Container App

The initial deployment runs Microsoft's public hello-world image on port 80 without
ACR authentication. `AcrPull` is assigned after the app exists, avoiding a dependency
cycle during initial provisioning. This placeholder is **not** the application — it has
no secrets and no database access. Configuration turns it into the running application:
it stores the secrets, sets the environment variables, switches ingress to port 3000 and
replaces the placeholder with the Lab Tenant Manager image.

The template already set both Power Platform region variables; do not overwrite them.

### Option 1 — Configuration script (recommended)

The script discovers the Container App, Cosmos account and FQDN from the deployment outputs,
retrieves the Cosmos key, sets every secret and environment variable (including the
`COSMOS_KEY` secret reference and the master-admin allow-list), switches to port 3000 and the
GHCR image, and adds the four redirect URIs. It checks each Azure CLI exit code and never prints
or stores secrets.

```powershell
./deploy/scripts/configure-containerapp.ps1 `
  -ResourceGroup rg-lab-tenant-manager `
  -ClientId <app-registration-client-id> `
  -OperatorTenantId <your-operator-tenant-id> `
  -MasterAdminEmails admin@yourdomain.com `
  -MailSenderUpn noreply@yourdomain.com
```

You are prompted securely for the client secret (no echo). Pass `-ContainerAppName`,
`-CosmosAccountName` and `-Fqdn` explicitly if you used a non-default deployment name.

### Option 2 — Manual (Azure CLI)

```bash
CA=ca-ltm          # from deployment output: containerAppName
RG=rg-lab-tenant-manager
COSMOS=cosmos-ltm  # from deployment output: cosmosAccountName

# Cosmos primary key — the app authenticates to Cosmos DB with this account key.
# Without it, every request fails with "Required Header authorization is missing".
COSMOS_KEY=$(az cosmosdb keys list -n $COSMOS -g $RG --type keys \
  --query primaryMasterKey -o tsv)

# Secrets
az containerapp secret set -n $CA -g $RG --secrets \
  "cosmos-key=$COSMOS_KEY" \
  "ad-client-secret=<your-client-secret>" \
  "nextauth-secret=$(openssl rand -base64 32)" \
  "auth-secret=$(openssl rand -base64 32)"

# Non-secret environment variables (set the master-admin allow-list so /admin is reachable)
az containerapp update -n $CA -g $RG --set-env-vars \
  "AZURE_AD_CLIENT_ID=<app-registration-client-id>" \
  "OPERATOR_TENANT_ID=<your-operator-tenant-id>" \
  "NEXTAUTH_URL=https://<your-container-app-fqdn>" \
  "MAIL_SENDER_UPN=noreply@yourdomain.com" \
  "TENANT_MASTER_ADMIN_EMAILS=admin@yourdomain.com" \
  "PP_DEFAULT_CURRENCY=EUR" \
  "PP_DEFAULT_LANGUAGE=1033" \
  "USAGE_LOCATION=DE"

# Wire secrets into env vars (COSMOS_KEY included)
az containerapp update -n $CA -g $RG --set-env-vars \
  "COSMOS_KEY=secretref:cosmos-key" \
  "AZURE_AD_CLIENT_SECRET=secretref:ad-client-secret" \
  "NEXTAUTH_SECRET=secretref:nextauth-secret" \
  "AUTH_SECRET=secretref:auth-secret"

az containerapp ingress update -n $CA -g $RG --target-port 3000
az containerapp update -n $CA -g $RG \
  --image ghcr.io/holgerimbery/lab-tenant-manager:latest
```

A healthy revision or an allocated FQDN does **not** prove database access. After the new
revision is ready, sign in at `https://<your-fqdn>/sign-in` (Admin Portal) and open
`https://<your-fqdn>/admin` to confirm Cosmos connectivity.

See [Configuration Reference](Configuration-Reference.md) for all available variables.

## Add Redirect URIs

Now that you have the Container App FQDN, go back to the app registration and add the redirect URIs:

```bash
CLIENT_ID=<your-app-id>
FQDN=<your-container-app-fqdn>

az ad app update --id $CLIENT_ID \
  --web-redirect-uris \
    "https://$FQDN/api/auth/callback/microsoft-entra-id" \
    "https://$FQDN/api/auth/onboard-callback" \
    "https://$FQDN/api/auth/adminconsent-callback" \
    "https://$FQDN/api/auth/callback/tenant-maker"
```

## Development Worker

The template sets `DEVELOPMENT_WORKER_ENABLED=true`, which runs the worker for [development environments](Development-Environments) next to the web server. Deployments created before v0.7.0 need it once:

```bash
az containerapp update -n $CA -g $RG --set-env-vars DEVELOPMENT_WORKER_ENABLED=true
```

Image updates keep existing environment variables.

## Updating to a New Version

```bash
az containerapp update -n $CA -g $RG \
  --image ghcr.io/holgerimbery/lab-tenant-manager:latest
```

To pin to a specific tag (release tags use a `v` prefix):

```bash
az containerapp update -n $CA -g $RG \
  --image ghcr.io/holgerimbery/lab-tenant-manager:v0.7.0
```
