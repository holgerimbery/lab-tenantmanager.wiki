# Architecture

## Overview

**MATE365 — Tenant Manager** is a multi-tenant SaaS web application running as an **Azure Container App** in your operator Azure subscription. It manages Microsoft 365 tenants for workshops and labs and for ongoing development with Power Platform, Copilot Studio & AI. Workshop and lab tenants use pre-provisioned participant environments; development tenants provide governed self-service environments for security-group members (see [Development Environments](Development-Environments)). Both modes run side by side using separate tenants.

## System Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│  Operator Tenant (your Azure subscription)                           │
│                                                                      │
│  ┌──────────────────────────┐   ┌───────────────────────────────┐   │
│  │  Azure Container App     │   │  Multi-tenant App Registration │   │
│  │  lab-tenant-manager      │◄──│  • OIDC login (operator admins)│   │
│  │  (Next.js 14)            │   │  • Mail.Send (Application)     │   │
│  └────────────┬─────────────┘   │  • Graph + BAP app permissions │   │
│               │                 └───────────────────────────────┘   │
│  ┌────────────▼─────────────┐                                        │
│  │  Azure Cosmos DB         │  ← tenant, code, labuser, audit docs   │
│  │  Azure Key Vault         │  ← per-tenant delegated refresh tokens │
│  │  Azure Container Registry│  ← app image (private copy)           │
│  └──────────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────────┘
         │
         │  MS Graph API (app permissions — client credentials)
         │  Power Platform BAP API (delegated — stored refresh token)
         ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Managed Tenant (Microsoft 365 — workshop/lab or development)        │
│  • Workshop mode: create/delete labadmin* users                       │
│  • Assign licenses via security group                                │
│  • Provision Power Platform Developer environments (with Dataverse)  │
│  • Set Maker Welcome routing per user                                │
│  • Development mode: members of an existing group sign in to the     │
│    maker portal and create developer environments (DLP, quotas)      │
└──────────────────────────────────────────────────────────────────────┘
```

## Azure Resources

| Resource | Purpose |
|----------|---------|
| **Azure Container App** | Hosts the web application (`minReplicas: 1` — background jobs and the development worker run in-process) |
| **Container Apps Environment** | Networking boundary for the Container App |
| **Azure Cosmos DB** (serverless) | Stores tenant records, workshop codes, lab users, audit log, onboarding sessions |
| **Azure Key Vault** | Stores per-tenant delegated refresh tokens, encrypted at rest by Azure |
| **Azure Container Registry** | Private copy of the container image (used for deployment) |

## Key Design Decisions

| Decision | Reason |
|----------|--------|
| Delegated token stored in Key Vault at onboarding | Dataverse bootstrap in Developer environments requires a licensed-user delegated token — app-only is insufficient |
| `minReplicas: 1` | Background provisioning jobs run in-process; scaling to zero would lose queued work |
| Durable development jobs | Development environment requests are stored in Cosmos DB and processed by a worker (`DEVELOPMENT_WORKER_ENABLED=true`) with leases, so a restart resumes them |
| Own accounts in development mode | Makers sign in with their own work account (`/api/auth/callback/tenant-maker`); the app never stores their credentials |
| Single multi-tenant app registration | One registration works across workshop, lab, and development tenants; each tenant's Global Admin consents once |
| Refresh token per tenant | Allows re-provisioning without requiring the global admin to consent again |
| Operator-tenant mailbox for email | `*.onmicrosoft.com` senders are often blocked externally; operator-tenant mailboxes are trusted |

## Data Model (Cosmos DB)

Container: `lab-data`, partition key: `/tenantId`

| `_type` | Description |
|---------|-------------|
| `tenant` | Managed tenant record — domain, group ID, status, global admin UPN, optional sender/welcome message |
| `code` | Workshop redemption codes with optional expiry and usage limit |
| `labuser` | Provisioned user — environment info, XOR-encrypted initial password, participant email |
| `audit` | Audit log entries per tenant (provisioned, email_resent, cleanup, etc.) |
| `onboarding_session` | Short-lived OAuth state (TTL 1 h); deleted after callback |
| participant settings | Per-tenant participant source (created accounts or existing group), required licenses and development policy |
| development requests / jobs | Maker environment requests, their background jobs and leases, expiry and renewal state |

## Security Model

- SaaS admin access restricted to operator tenant via `OPERATOR_TENANT_ID`
- Managed tenant global admin credentials **never stored** — only a Key Vault-backed refresh token
- Managed identity used for ACR pull and Key Vault access; Cosmos DB uses its account key and the app registration uses a client secret, both stored as Container App secrets (not plain environment variables)
- Initial user passwords XOR-encrypted with `AUTH_SECRET` at rest
- All Graph operations on managed tenants use app-only client credentials after onboarding
