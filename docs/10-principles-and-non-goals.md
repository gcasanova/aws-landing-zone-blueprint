# Principles and Non-Goals

This blueprint is opinionated. The intent is to produce AWS foundations that:
- scale across teams and workloads
- remain governable after 12–24 months
- minimize bespoke “snowflake” configurations

## Principles

### P1. Multi-account by default
Accounts are the primary security and blast-radius boundary. Workloads do not share an account unless there is a strong reason.

### P2. Identity is centralized and explicit
Human access is mediated through IAM Identity Center (SSO) with:
- group-based assignments
- permission sets as the unit of privilege
- short-lived sessions
- break-glass as an exception with audit trail

### P3. Centralize audit evidence
CloudTrail, Config (as applicable) and key security telemetry are centralized into dedicated accounts with clear retention.

### P4. “Guardrails, not gates”
Baseline controls prevent common footguns (e.g., disabling logging, unapproved regions) without paralyzing teams.

### P5. IaC-first for repeatability
Foundations are built and evolved via IaC + PR workflows. ClickOps is allowed only for initial bootstrap or emergency recovery (and then backported).

### P6. Day-2 matters
A landing zone is a product. It needs an operating model, ownership and lifecycle processes.

## Non-goals (explicitly out of scope for this repo)

- A full production Terraform implementation for every component
- Application platform design (EKS, service mesh, CI/CD) beyond foundational patterns
- Vendor-specific security tooling integrations (these are optional add-ons)
- On-prem / SD-WAN connectivity deep dives (covered only at the interface level)

## Assumptions

- AWS Organizations is used (single org for the client unless explicitly required otherwise)
- Control Tower is used when starting greenfield or when governance maturity is low/medium
- Identity Center is the default for interactive access
