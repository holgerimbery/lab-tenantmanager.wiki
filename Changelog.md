# Changelog

All releases are published on the [Releases page](https://github.com/holgerimbery/lab-tenantmanager/releases).

---

## Recent functionality — beyond v0.7.0

- **Workshop operations:** workshop sessions, time-limited instructor access, participant workspaces, and a session-scoped help board.
- **Developer portal:** guided configuration readiness, read-only eligibility previews, admin diagnostics, per-user license repair, and safe environment recovery.
- **Operational safeguards:** readiness snapshots, cleanup previews, audit and recovery timeline, holds, safe account saves, and confirmed initial cleanup.
- **Starter kits and solutions:** reusable starter kits, a private global GitHub catalog, exact-commit imports, recoverable review-PR exports, and deletion of stored solution ZIPs. See [Starter Kits and Solutions](Starter-Kits-and-Solutions).
- **Notifications and reliability:** an in-app lifecycle inbox, opt-in email notifications through the configured operator mailbox, permission and consent checks, delegated-email diagnostics, Graph throttling recovery, and durable license retries.

---

## [0.7.0] — Development environment manager

### Features
- **Onboarding purpose choice** — pick *Workshop lab* or *Development environments*; after consent the app opens the setup wizard or the development checklist automatically
- **Security-group participants** — use members of an existing Entra security group instead of created accounts; required licenses and free seats are checked against the member count (validate only or assign missing)
- **Development environment manager** — group members sign in to a maker portal with their own accounts and create, renew and delete developer environments; region, quotas, DLP policies, retention and optional Managed Environment groups are enforced. See [Development Environments](Development-Environments)
- **Mode column** on dashboard and tenant list
- **Recovery** — retry a failed participant environment or Lab - Admin / Lab - Target without rerunning setup
- **Safe cleanup and removal** — only resources the app created are deleted; removal is blocked while development environments exist
- PAC CLI 2.12.1 with `--macro-region` (`PP_PAC_MACRO_REGION`), managed-governance polling, ALM pipelines guide

### Upgrade notes
- Add redirect URIs `/api/auth/adminconsent-callback` and `/api/auth/callback/tenant-maker`
- Set `DEVELOPMENT_WORKER_ENABLED=true` (new ARM deployments set it automatically)

---

## [0.6.0] — Role-based tenant access

- Master Admin / Tenant Admin model (`TENANT_MASTER_ADMIN_EMAILS`, `TENANT_ADMIN_EMAILS`), tenant ownership and delegated management
- Fix: container startup crash (`EACCES: mkdir /app/.next/cache`)

---

## [0.5.0] — First public baseline

### Features
- Multi-tenant onboarding via delegated consent flow
- Power Platform Developer environment provisioning (with Dataverse) per participant
- Workshop code system with optional expiry and usage limits
- Automated credential email delivery via operator-tenant `Mail.Send`
- Pre-flight checks (tenant reachability, licenses, delegated token)
- Lab cleanup — removes `labadmin*` users and their environments
- Re-authorization flow for expired delegated Power Platform tokens
- Per-tenant email sender override and welcome message
- Audit trail per tenant
- Managed identity for ACR pull and Key Vault access
- Deployed as Azure Container App from `ghcr.io/holgerimbery/lab-tenant-manager:latest`
