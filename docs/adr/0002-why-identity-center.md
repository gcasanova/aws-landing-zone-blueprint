# ADR-0002: IAM Identity Center as the default for human access

## Status
Accepted

## Context
Enterprises need:
- rapid onboarding/offboarding
- auditable, group-based access
- reduced reliance on long-lived credentials
- a consistent access model across many accounts

## Decision
Use AWS IAM Identity Center (SSO) as the default entry point for interactive human access.
Permissions are expressed as permission sets and assigned to groups across accounts/OUs.

## Consequences
Positive:
- centralized access management
- reduced static credentials
- consistent access patterns across accounts
- easier access reviews

Tradeoffs:
- requires upfront design of permission sets and group strategy
- SSO outages require a break-glass path
