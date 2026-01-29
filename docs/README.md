# AWS Landing Zone Blueprint — Docs Index

This directory contains the blueprint documentation for AWS foundations: account model, identity/access, logging/audit, guardrails, networking, and day-2 operations.

If you're new to the repo, read in this order.

## 1) Foundations overview (recommended reading order)
1. [Principles & non-goals](./10-principles-and-non-goals.md)  
2. [Account & OU model](./20-account-ou-model.md)  
3. [Identity Center (SSO) access model](./30-identity-center-sso.md)  
4. [Logging & audit baseline](./40-logging-audit.md)  
5. [Guardrails (SCP) baseline](./50-guardrails-scp.md)  
6. [Networking overview](./60-networking-overview.md)  
7. [Operating model (Day-2)](./80-operating-model.md)  
8. [Delivery phases](./90-delivery-phases.md)

## 2) ADRs (Architecture Decision Records)
Decision records exist to make trade-offs explicit and reviewable.

- [ADR-0001: Multi-account as the default boundary](./adr/0001-why-multi-account.md)
- [ADR-0002: IAM Identity Center as the default for human access](./adr/0002-why-identity-center.md)
- [ADR-0003: Default to TGW hub/spoke; Cloud WAN when global backbone is required](./adr/0003-why-tgw-hub-spoke.md)

## 3) How to use this blueprint
A practical approach:

- Start with **account/OU model** and **identity** decisions.
- Lock in **logging/audit invariants** early (evidence integrity).
- Roll out the **minimal guardrail set** to Sandbox/NonProd first, then Prod.
- Implement the **network backbone** to match the connectivity matrix.
- Add **account vending** once the baseline model is stable.
- Establish the **operating model** (change control, exceptions, health checks) before onboarding many teams.

For a sequenced plan, see: [Delivery phases](./90-delivery-phases.md).

## 4) Related artifacts (outside docs/)
Templates and checklists live in `/templates`:

- Discovery questionnaire: [`../templates/discovery-questionnaire.md`](../templates/discovery-questionnaire.md)
- Account request example: [`../templates/account-request.yaml`](../templates/account-request.yaml)
- Monthly health check: [`../templates/landing-zone-health-check.md`](../templates/landing-zone-health-check.md)

## 5) Contributing / extending
When extending this blueprint:
- Add new decisions as ADRs in `docs/adr/`.
- Keep docs small and single-purpose (one topic per file).
- Prefer linking to implementation repos (Terraform/modules) instead of embedding large codebases here.
