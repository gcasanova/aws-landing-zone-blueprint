# Delivery Phases (from zero to a usable landing zone)

This document describes a practical phased plan to deliver AWS foundations.
The phases are designed to be incremental, testable and to minimize rework.

## Guiding rule: foundations before workloads
Workloads should not be onboarded until:
- identity access model is live (SSO + break-glass)
- org-wide audit logging is delivering to Log Archive
- basic guardrails are in place (at least region + logging protection)

## Phase 0 — Discovery & Design (1–2 weeks)
**Outcome:** a decision-backed blueprint and an executable plan.

### Activities
- Current-state review (org/account inventory, identity, network, logging)
- Requirements and constraints (regions, compliance, hybrid connectivity)
- Define target model:
  - OUs/accounts and ownership
  - identity model (groups, permission sets, prod access posture)
  - network model (TGW default vs Cloud WAN criteria)
  - logging/audit baseline and retention targets
  - guardrails baseline (SCP set)

### Deliverables
- Architecture diagram + connectivity matrix
- Documented decisions (ADRs)
- Backlog + rollout plan (nonprod first)
- Risks and “known unknowns”

### Acceptance criteria
- Stakeholders agree on OU/account archetypes and connectivity intent
- Security signs off on logging invariants and break-glass approach

---

## Phase 1 — Bootstrap Core Accounts (1–2 weeks)
**Outcome:** secure base accounts exist and can be operated safely.

### Activities
- Validate Control Tower landing zone approach (greenfield vs existing org)
- Establish/confirm core accounts:
  - Log Archive
  - Security/Audit
  - Network
  - Shared Services
- Enable Identity Center baseline:
  - groups + permission sets
  - initial assignments
  - break-glass path defined and tested

### Deliverables
- Core accounts configured and owned
- Identity Center baseline documented
- Initial runbooks (break-glass, access request)

### Acceptance criteria
- Engineers can access accounts via SSO
- Break-glass works and is auditable

---

## Phase 2 — Logging & Audit Baseline (1 week)
**Outcome:** org-wide audit evidence is centralized and protected.

### Activities
- Enable org CloudTrail and central delivery to Log Archive
- Configure retention/lifecycle policies
- Set alarms/alerts for logging integrity (stop logging, delivery failures)
- Optionally enable Config in core/prod accounts per strategy

### Deliverables
- Central log buckets + policies + KMS keys (as designed)
- Alerts for logging tampering and failures
- Evidence location documented (where investigators look)

### Acceptance criteria
- CloudTrail events from multiple accounts arrive in Log Archive
- Alerts trigger on simulated “stop logging” attempts (in a safe test env)

---

## Phase 3 — Guardrails Baseline (1 week)
**Outcome:** foundational invariants are protected by org-level safety rails.

### Activities
- Apply minimal SCP set:
  - region allowlist
  - protect CloudTrail/log archive
  - protect Organizations/Control Tower primitives
- Roll out in order:
  1) Sandbox / NonProd OU
  2) Workloads Prod OU
- Define exception process (time-bound)

### Deliverables
- SCPs attached by OU with documentation
- Exception workflow + owners defined

### Acceptance criteria
- Guardrails are active without blocking standard workflows
- Exceptions are possible but controlled and logged

---

## Phase 4 — Network Backbone (2–4 weeks)
**Outcome:** repeatable workload connectivity pattern is live.

### Activities (TGW default)
- Deploy TGW in Network account
- Define route tables to match connectivity matrix (segmentation)
- Shared services VPC pattern established (DNS resolver endpoints if required)
- Define egress strategy (local vs centralized; document and implement chosen pattern)
- Define onboarding process for new spokes (runbook)

### Deliverables
- Backbone deployed and documented
- One or two pilot workload VPCs attached as spokes
- DNS forwarding model validated (if applicable)

### Acceptance criteria
- Pilot workloads can reach shared services as intended
- Prod/nonprod segmentation is enforced and testable
- Change workflow for routes/attachments is in place

---

## Phase 5 — Account Vending (2–4 weeks, parallelizable)
**Outcome:** new accounts are provisioned consistently via PR-driven workflow.

### Activities
- Define account request spec (YAML/JSON)
- Implement validation + policy checks in CI
- Automate:
  - account creation/move to OU
  - baseline tags/budgets
  - identity assignments (permission sets)
  - baseline logging hooks (where applicable)
- Document archetypes and ownership

### Deliverables
- Account vending repo + pipeline
- Templates and runbooks for account requests
- Example accounts provisioned through the workflow

### Acceptance criteria
- A new account can be created via PR within defined SLA
- Baseline controls are applied automatically

---

## Phase 6 — Handover & Enablement (1 week)
**Outcome:** teams can use the landing zone safely and independently.

### Activities
- Walkthrough sessions (recorded if helpful)
- Publish “paved roads”:
  - how to request an account
  - how to get access
  - how to attach a VPC / request connectivity
  - how to request exceptions
- Establish cadence:
  - monthly health checks
  - quarterly governance review

### Deliverables
- Operating model finalized
- Runbooks and templates published
- Backlog for next quarter

### Acceptance criteria
- Client team can execute standard workflows without you
- Health checks have owners and schedule

---

## Notes on sequencing
- Phases 2 and 3 (logging + guardrails) should happen early and are often quick wins.
- Network backbone and account vending can be built in parallel once the core model is agreed.
- If Cloud WAN is chosen from day 1, Phase 4 becomes “Cloud WAN core network + segments” with the same connectivity intent.
