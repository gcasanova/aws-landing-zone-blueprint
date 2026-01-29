# Operating Model (Day-2)

A landing zone is not a one-time setup. It’s a product that evolves.
This document defines ownership, workflows and checks that keep AWS foundations healthy.

## Goals
- Keep foundations stable while teams ship quickly
- Make changes predictable, auditable and reversible
- Prevent “snowflake drift” across accounts

## Ownership (minimum roles)

### Platform / Cloud Foundations
Owns:
- Control Tower / Organizations structure (OUs, account placement)
- Network backbone primitives (TGW, shared DNS, central egress patterns)
- IaC pipelines and baseline modules
- Account vending process and templates

### Security
Owns:
- logging/audit requirements and retention
- delegated admin for security services (GuardDuty/Security Hub etc.)
- detection/alerting for foundation integrity (logging disabled, break-glass use)
- access review policy and evidence expectations

### Workload Teams
Own:
- resources inside their workload accounts (VPCs, compute, apps)
- complying with baseline guardrails and paved roads
- proposing changes via PRs (account requests, baseline needs, exceptions)

## Change workflows

### W1: Foundation changes (org/network/guardrails)
Used for:
- SCP updates
- new OU / re-org
- TGW route-table changes / segmentation changes
- logging baseline changes

Workflow:
1. Change proposed via PR in the foundations repo(s)
2. Design review (Platform + Security)
3. Approval with documented rationale (ADR if impactful)
4. Deployment via CI/CD (nonprod first, then prod)
5. Post-change verification (health checks)

### W2: Account request / provisioning (vending)
Used for:
- new workload accounts
- new sandbox accounts
- moving accounts across OUs (rare; controlled)

Workflow (recommended):
1. PR adds/updates an account request spec
2. Automated validation + policy checks
3. Approval by Platform (and Security for Prod)
4. Automated provisioning + baseline application
5. Handover: owners confirmed, access assigned, budgets/tags applied

### W3: Exception requests
Used for:
- temporary region expansion
- temporary elevated permissions
- deviations from baseline (e.g., public endpoint necessity)

Workflow:
1. Ticket/PR with justification + expiry date
2. Security review for risk acceptance
3. Implementation via explicit allowlist or scoped exception policy
4. Automatic reminder/expiry and post-review

Principle: exceptions are **time-bound** and **observable**.

## Access management

### Baseline access
- Humans access AWS via IAM Identity Center (SSO)
- Workload accounts:
  - NonProd: broader write access is acceptable
  - Prod: prefer changes via CI/CD roles; human write access is limited

### Break-glass
- Exists for critical accounts and is tested
- Every use produces:
  - alert + incident/ticket
  - post-incident review
  - access review outcome

## Release management for foundations

Recommended environments:
- **Sandbox OU / NonProd** as the proving ground for guardrails and foundation changes
- **Prod OU** receives promoted changes after validation

Recommended practice:
- version/tag foundation releases (e.g., `v0.3`)
- maintain a changelog of guardrail and baseline updates
- keep rollback plans for network and access changes

## Health checks (minimum)

### Weekly (lightweight)
- CloudTrail org trail delivering with no errors
- Alerts for “logging disabled / tampered” are functional
- No unexpected changes to log archive bucket policies / KMS keys
- GuardDuty/Security Hub (if enabled) reporting across accounts

### Monthly (foundation review)
- Account inventory matches intended model (no unknown accounts)
- Access review for elevated groups (PlatformAdmin/SecurityAdmin)
- SCP changes reviewed and documented
- Drift review: baseline resources and policies match expected state

### Quarterly (governance)
- Reassess OU and segmentation model
- Review exception count and reasons (trend)
- Validate incident/break-glass procedure in a tabletop exercise
- Cost allocation hygiene check (tag coverage)

## Required artifacts (keep it boring and consistent)
- Architecture diagram + current-state vs target
- ADRs for major decisions
- Runbooks: break-glass, account provisioning, network changes
- A “Foundations backlog” with priorities and owners

## Metrics (simple, actionable)
- % of accounts with baseline logging enabled (target: 100%)
- number of break-glass events (target: near 0; investigate all)
- number of expired exceptions still active (target: 0)
- time to provision a new account (target: days, not weeks)
