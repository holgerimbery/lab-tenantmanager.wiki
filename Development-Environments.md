# Development Environments

**Development environment management** is one of the two equally supported modes in **MATE365 — Tenant Manager**, alongside workshop and lab management. Members of an existing Entra security group sign in with their **own** accounts and create Power Platform developer environments themselves. Licenses, quotas, region, DLP and retention are enforced by the app.

Workshop and development tenants can run side by side in the same installation. Use separate tenants for each. The **Mode** column on the dashboard and tenant list shows each tenant's mode.

---

## One-time prerequisites

| Requirement | How |
|-------------|-----|
| Maker sign-in redirect URI | Add `https://<fqdn>/api/auth/callback/tenant-maker` to the app registration (see [App Registration](App-Registration)) |
| Development worker | `DEVELOPMENT_WORKER_ENABLED=true` on the Container App. The ARM template sets it; for older deployments run `az containerapp update -n <ca> -g <rg> --set-env-vars DEVELOPMENT_WORKER_ENABLED=true` |
| At least one replica | `minReplicas: 1` (default in the template) so the worker keeps processing jobs |
| DLP policy | At least one existing tenant DLP policy that covers new environments. Note its GUID |
| Licenses | Group members need the licenses you require (for example the Power Apps Developer Plan) |

---

## Setup

1. **Tenants → Onboard Tenant**, choose **🛠️ Development environments**, enter the tenant domain and click **Generate Onboarding Link**.
2. The tenant's Global Admin opens the link and grants consent.
3. The app opens **Participants & development** automatically, with *Existing security group* and *Development* preselected. A **Getting started** checklist shows what is left:
   1. Pick the security group whose members may create environments.
   2. Tick the required license SKUs. Choose **Validate only** (default — members without a license are blocked) or **Assign missing**.
   3. Set the policy: region, name prefix, environments per member (1–3) and per tenant, at least one DLP policy GUID, retention days and renewal. Optionally require Managed Environments in an environment group with published rules.
   4. Save the configuration and use **Preview** for a read-only view of members, license status and free seats.
   5. Copy the **maker portal link** (`https://<fqdn>/sign-in?portal=developer`) and share it with the members.

Existing tenants: open the tenant page → **Configure participants & development**.

## Readiness and recovery

The guided setup highlights configuration still needed before the maker portal is shared. The eligibility preview does not make changes; use it to review group membership, required licenses and available seats. Admin diagnostics help investigate configuration and permission or consent issues.

When a member is blocked by a missing license, administrators can repair that member's license without repeating tenant setup. Safe environment recovery helps administrators address failed provisioning.

---

## Maker flow

1. Member opens the maker portal link and signs in with their own work account.
2. Member creates a developer environment within the quota. Creation runs in the background (several minutes); the portal shows status and the URL.
3. Member renews the environment before it expires, or deletes it when done.

Expired environments get a grace period and are then deleted automatically. Administrators see and can delete every environment on **Participants & development**.

---

## License checks

For each required SKU:

```
additional seats = eligible members missing that SKU
available seats  = max(0, enabled seats - consumed seats)
```

Required SKUs are combined with AND. Unreachable Graph or license APIs block provisioning instead of being ignored.

---

## Governance tips

- For strict quotas, restrict Developer environment creation in Power Platform admin center to **Only specific admins**; otherwise users can create environments outside the app.
- Membership is rechecked when requests are processed and periodically. Removing a member or a license blocks new requests and marks existing environments for compliance review — it never deletes the user account.
- The app only deletes environments it created. Pre-existing environments and the security group itself are never touched.
- Removing a development tenant is blocked until all its development environments are deleted.

---

## Publishing to Lab - Target

Power Platform pipelines from developer environments to a target environment are configured manually by an administrator in the Power Platform admin center.
