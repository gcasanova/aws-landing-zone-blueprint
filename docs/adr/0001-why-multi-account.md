# ADR-0001: Multi-account as the default boundary

## Status
Accepted

## Context
Single-account setups become ungovernable as teams and workloads grow:
- IAM sprawl
- shared blast radius
- unclear ownership
- conflicting security requirements

## Decision
Adopt a multi-account model as the default. Workloads are isolated by account and accounts are grouped into OUs that map to governance intent.

## Consequences
Positive:
- clearer ownership boundaries
- reduced blast radius
- easier guardrails via SCPs
- safer separation of prod/non-prod

Tradeoffs:
- cross-account networking and IAM become first-class concerns
- more upfront design work (account archetypes, vending process)
