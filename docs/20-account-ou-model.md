# Account & OU Model

This document defines a scalable AWS Organizations layout: OUs, account archetypes, ownership and lifecycle.

## Goals
- Clear separation of duties (security/network/platform vs workload teams)
- Predictable onboarding of new workloads via an account vending workflow
- Minimal “special cases” while supporting enterprise needs

## Recommended core accounts (Control Tower-aligned)

| Account | Purpose | Owner |
|---|---|---|
| Management (root) | Org management. No workloads. | Platform/Security |
| Log Archive | Centralized logs (CloudTrail, Config snapshots, etc.) | Security |
| Audit / Security Tooling | Security services, investigations, delegated admin | Security |
| Network | Shared network backbone (TGW, shared routing, DNS resolvers) | Platform/Network |
| Shared Services | Shared services VPCs (CI runners, internal tooling, AD/SSO helpers) | Platform |

Notes:
- Keep “Management” extremely locked down.
- Prefer delegated admin patterns (Security account) over granting wide rights in Management.

## OU layout (practical)

A simple OU tree that scales:

- **Security**
  - (Audit / Security Tooling)
  - (Log Archive)
- **Infrastructure**
  - Network
  - Shared Services
- **Workloads**
  - Prod
  - NonProd
- **Sandbox**
  - Team sandboxes / experimentation (optional, tightly constrained)
- **Suspended / Quarantine**
  - For decommissioning or incident containment

### Why this layout works
- Security accounts are isolated and governed separately
- Infrastructure accounts are stable “platform primitives”
- Workloads are separated by environment (prod vs non-prod) to reduce risk
- Sandbox is where teams can move fast with stricter guardrails

## Workload account archetypes

Define a small set of account “shapes” (archetypes). The account vending workflow provisions these consistently.

### A1. Workload NonProd
- relaxed spend limits vs prod
- broader developer access
- still cannot disable logging / leave allowed regions / bypass security baselines

### A2. Workload Prod
- stricter IAM boundaries
- stricter change control
- tighter SCPs (regions, security services required, encryption expectations)

### A3. Data / Shared (optional)
- for data platforms shared across workloads
- careful with cross-account access design

## Naming conventions

### Account naming
Use a consistent pattern; examples:
- `net-core`
- `sec-audit`
- `log-archive`
- `svc-shared`
- `app-<product>-nonprod`
- `app-<product>-prod`

### Email addresses
Use a predictable mailbox scheme:
- `aws+<account-name>@company.tld`

## Ownership and responsibility (minimum)

| Layer | Responsible |
|---|---|
| Org / Control Tower / Guardrails | Platform + Security |
| Network backbone (TGW, DNS, egress) | Platform/Network |
| Workload account app resources | App teams |
| Central logging & detection | Security |

## Baseline controls by OU (high level)

- **Security OU:** extremely restricted; prevent changes to log pipelines; restrict regions
- **Infrastructure OU:** restrict public exposure; enforce approved patterns for networking
- **Workloads Prod OU:** strict region allowlist; prevent disabling security baselines; require encryption
- **Workloads NonProd OU:** similar but slightly more permissive
- **Sandbox OU:** strict budget and guardrails; no peering outside approved interfaces

(Concrete SCP examples belong in `docs/50-guardrails-scp.md`.)

## Account lifecycle

1. **Request** (PR-based): account metadata + archetype
2. **Provision**: account created, moved into OU, baseline applied
3. **Bootstrap**: identity assignments, logging, tagging, budgets, baseline roles
4. **Operate**: periodic health checks (drift, IAM sprawl, logging integrity)
5. **Decommission**: quarantine OU → evidence retention → closure

## Interfaces to other parts of the blueprint
- Identity model: `docs/30-identity-center-sso.md`
- Logging model: `docs/40-logging-audit.md`
- Account vending workflow: `docs/70-account-vending-interface.md`
