# Onboarding a Tenant

## Overview

"Onboarding" means giving **MATE365 — Tenant Manager** permission to manage a Microsoft 365 tenant for workshops, labs, or development environments. Both modes use the same onboarding flow. It requires the tenant's **Global Admin** to consent once via a URL you generate.

After onboarding, the app uses app-only client credentials (MS Graph) and a stored delegated Power Platform token (Key Vault) for all subsequent operations — no recurring access from the global admin.

---

## Admin Access Model

- **Master Admin** — sees and manages all tenants. Configured via `TENANT_MASTER_ADMIN_EMAILS`.
- **Tenant Admin** — can access and manage only the tenants they onboarded or were explicitly granted access to. Configured via `TENANT_ADMIN_EMAILS`.
- **Tenant ownership** — the user who onboards a tenant automatically becomes its manager.
- **Delegated management** — a tenant admin can share management rights with other admins directly from the tenant detail page.

Environment variables:

```bash
TENANT_ADMIN_EMAILS=user1@example.com,user2@example.com
TENANT_MASTER_ADMIN_EMAILS=masteradmin@example.com
```

If neither variable is set, the previous behavior is preserved for backward compatibility: all authenticated users are allowed.

---

## Operator Steps

### 1. Start onboarding

1. Sign in to the app with your operator tenant account.
2. Go to **Tenants → Onboard Tenant**.
3. Choose what the tenant is for:
   - **🎓 Workshop lab** — the app creates `labadmin*` accounts with their own environments; participants claim them with a workshop code.
   - **🛠️ Development environments** — members of an existing security group create governed developer environments themselves. See [Development Environments](Development-Environments).
4. Enter the tenant's `*.onmicrosoft.com` domain and click **Generate Onboarding Link**.

### 2. Global Admin consent

Send the link to the tenant's **Global Admin** (not your operator account). They open it, sign in to that tenant and grant consent for:

- Application permissions (Graph — User, Group, Directory, License)
- Power Platform delegated permission (`User` scope)

MFA is supported. The page you started from advances automatically once consent is complete.

### 3. Setup opens automatically

- **Workshop** tenants open the **Setup wizard**.
- **Development** tenants open **Participants & development** with a *Getting started* checklist.

Until setup is finished the tenant status is `pending_review`. The **Mode** column on the dashboard and tenant list shows *Workshop* or *Development*.

> A 403 for Power Platform environments on the first load is normal — the app registers itself as a Power Platform management app. Reload after 10–15 seconds.

---

## Setup Wizard (Workshop)

1. **Environments to delete** — existing environments are listed; Developer environments are preselected.
2. **Users to delete** — `labadmin*` accounts are preselected. The Global Admin is never listed.
3. **Licenses** — SKUs assigned to participants via the security group, with available and consumed seats.
4. **Security group, welcome message and target environment** — group name (default `lab-participants`), message shown after redeem, and the *Lab - Target* name.
5. **Maximum participant accounts** — 1–200 accounts are pre-provisioned, each with its own Developer environment with Dataverse.
6. **Review & start** — deletions run immediately; provisioning continues in the background (25 accounts take about 15–30 minutes).

A workshop can also use members of an **existing security group** instead of created accounts. Configure this under **Participants & development**; the app checks seats against the number of members.

### Lab - Admin and Lab - Target

Workshop tenants with created accounts also get two managed Developer environments owned by the Global Admin: *Lab - Admin* and *Lab - Target* (for pipeline demos). If one fails, click **Retry Lab - Admin / Lab - Target environments** on the tenant page.

---

## Pre-flight Checks

Before running a workshop, use **Pre-flight checks** on the tenant detail page to verify that the tenant is reachable, the security group exists, enough licenses are available and the delegated Power Platform token is valid. If the token check fails, use **🔄 Re-authorize Delegated Token** (see below).

---

## Running a Workshop

1. Go to **Manage Codes** on the tenant page and generate a code (optional label). One code can be used up to the tenant quota; revoking it doesn't affect claimed accounts.
2. Optionally set a **Sender Email Address** override and a **Welcome Message**.
3. Share the code — participants go to `https://<your-fqdn>/redeem`.

### Participant flow

1. Participant opens `/redeem`, enters the workshop code and their personal email address.
2. The app hands out a **pre-provisioned** account with its own Developer environment.
3. Credentials (username, password, Power Apps and Copilot Studio URLs) are shown on screen and sent by email.

### Workshop sessions and participant support

Workshop sessions can include time-limited instructor access. Participants can use a workspace associated with their session and a help board scoped to that session. Lifecycle updates are available in the app inbox; users can opt in to email notifications, which are sent through the operator mailbox when configured.

### A participant environment failed

Open **Lab Users** and click **Retry environment** for that user. It reuses the account and never creates duplicates — don't rerun the setup wizard.

---
## Re-authorizing an Expired Delegated Token

Power Platform delegated refresh tokens can expire (typically after 90 days of inactivity) or may be missing if the global admin skipped Power Platform consent during onboarding.

1. On the tenant detail page, click **🔄 Re-authorize Delegated Token**.
2. A new consent URL is generated. Send it to the tenant's Global Admin.
3. After they consent, the token in Key Vault is refreshed — no other tenant data is affected.

---

## Cleanup and Removing a Tenant

**Cleanup** and **Remove Tenant** only delete what the app created:

- created lab accounts and their environments
- the recorded *Lab - Admin* / *Lab - Target* environments
- a security group the app created

Existing users, existing security groups and environments the app did not create are never touched. Remove Tenant then deletes all app records (tenant config, lab users, codes, audit entries) after you type the domain to confirm.

Review operational readiness snapshots and cleanup previews before cleanup. The audit and recovery timeline provides action history; operational holds are available for follow-up.

> Development tenants: delete all development environments first — removal is blocked while any exist.
>
> The operator (SaaS) tenant may appear in the list as `pending_review`. Leave it alone — don't run setup, cleanup or removal on it.

---
## Managing Claimed Users

On the **Users** tab of a tenant:

- See all provisioned accounts with claim status and participant email
- Edit the participant email address inline
- Click ✉️ to resend the credential email at any time
