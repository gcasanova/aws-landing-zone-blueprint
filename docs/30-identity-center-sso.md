# Identity Center (SSO) Access Model

This document defines a scalable AWS IAM Identity Center model:
- groups map to roles
- permission sets are the unit of privilege
- assignments are explicit and auditable

## Goals
- Least privilege without a permission explosion
- Fast onboarding/offboarding (HR/IdP-driven)
- Clear separation between human access and automation access

## Key concepts

### Groups
Groups represent job functions, not individuals:
- `platform-admins`
- `security-ops`
- `network-ops`
- `app-<team>-dev`
- `app-<team>-ops`
- `read-only-auditors`

### Permission sets
Permission sets represent capabilities:
- `PS-ReadOnly`
- `PS-BillingReadOnly`
- `PS-PlatformAdmin` (restricted to infra accounts)
- `PS-SecurityAdmin` (restricted to security accounts)
- `PS-NetworkAdmin` (restricted to network account)
- `PS-AppPowerUser-NonProd`
- `PS-AppReadOnly-Prod`

Keep the number of permission sets small and intentional.

### Assignments
Assignments are group → permission set → account/OU.
Prefer OU-level assignments for consistency, with overrides only when justified.

## Recommended baseline permission sets (starter)

1) **ReadOnly (global)**
- safe default for broad visibility
- includes CloudWatch read, EC2 read, etc.

2) **AppPowerUser-NonProd**
- allows provisioning and management in non-prod workload accounts
- explicitly excludes org-level, IAM admin and security-log controls

3) **AppReadOnly-Prod**
- prod is not for broad writes
- encourage CI/CD roles for changes, not humans

4) **PlatformAdmin (infra only)**
- for Network + Shared Services + Management tasks as required
- heavily limited membership

5) **SecurityAdmin (security only)**
- delegated admin for security services
- access to Log Archive tooling, investigations

## Break-glass (mandatory in enterprise contexts)

### What it is
A tightly controlled emergency access path used only when Identity Center or normal access paths fail.

### How to implement (practical)
- Dedicated IAM user or role in *each critical account* (or at least in Management/Security/Network)
- Hardware MFA enforced
- Stored credentials in an audited vault (with access approval)
- “Two-person rule” if possible (process + approvals)
- Every use produces an incident ticket + post-incident review

### Guardrails
- break-glass principal cannot be deleted casually
- CloudTrail alerts on break-glass usage (SIEM / notifications)

## Automation identities (separate from humans)
- CI/CD and provisioning should use IAM roles with:
  - scoped trust policies
  - permission boundaries where appropriate
  - short session duration
- No shared static access keys for humans

## Access request workflow (recommended)
- Access requests are ticketed (or PR-based for permission set changes)
- Periodic access reviews (quarterly for prod access, monthly for elevated access)

## Interfaces
- Guardrails: SCPs should prevent disabling Identity Center integrations in key accounts
- Logging: record and retain CloudTrail and Identity Center events centrally
