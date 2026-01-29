# Landing Zone Health Check (Monthly)

Use this checklist to verify AWS foundations remain intact and operable.
Record results and open follow-ups as tickets/PRs.

## 1) Organizations / Control Tower
- [ ] Account inventory matches expected model (no unknown accounts)
- [ ] Accounts are in the correct OUs
- [ ] Control Tower guardrails (if used) are in expected state
- [ ] No unauthorized changes in Management account

## 2) Identity Center (SSO)
- [ ] Identity Center is operational (logins work)
- [ ] Permission sets unchanged or changes reviewed/approved
- [ ] Elevated groups (PlatformAdmin/SecurityAdmin) membership reviewed
- [ ] Prod write access remains restricted as intended
- [ ] Break-glass procedure reviewed (see section 7)

## 3) Logging & Audit (Evidence Integrity)
- [ ] Org CloudTrail is enabled and delivering successfully
- [ ] No CloudTrail delivery errors in the last 30 days
- [ ] Log Archive S3 bucket policies unchanged (or changes approved)
- [ ] Log Archive KMS keys active and usable by required services
- [ ] Retention/lifecycle policies applied as intended
- [ ] (If used) AWS Config collecting where required

## 4) Guardrails (SCPs)
- [ ] SCP attachments match the OU mapping documentation
- [ ] No new SCP exceptions without justification + expiry
- [ ] Region allowlist effective (spot-check a denied region)
- [ ] CloudTrail protection effective (spot-check deny in a test account)

## 5) Network Backbone
- [ ] Connectivity matches the matrix (spot-check key paths):
  - [ ] Prod ↔ NonProd denied
  - [ ] Workloads → Shared Services allowed (as intended)
- [ ] TGW/Cloud WAN changes reviewed and documented (PR/ADR where applicable)
- [ ] DNS forwarding works (if centralized resolvers are used)
- [ ] Egress strategy still matches intent (local vs centralized)

## 6) Security Services (if enabled org-wide)
- [ ] GuardDuty enabled and reporting across accounts
- [ ] Security Hub enabled and aggregating findings
- [ ] Alerts/notifications routes working (email/ticket/pager)

## 7) Break-glass (Quarterly test recommended)
- [ ] Break-glass credentials stored in approved vault
- [ ] MFA enforced for break-glass
- [ ] Last break-glass use reviewed (if any)
- [ ] Quarterly tabletop or controlled test completed (date: ____)

## 8) Exceptions & Drift
- [ ] List active exceptions with owners and expiry dates
- [ ] No expired exceptions still active
- [ ] Review drift from baseline (IaC plan output / config diff)

## Summary
- Overall status: ✅ Healthy / ⚠️ Degraded / 🚨 Action required
- Top 3 risks:
  1.
  2.
  3.
- Actions opened:
  - [ ] Ticket/PR: ____ Owner: ____ Due: ____
  - [ ] Ticket/PR: ____ Owner: ____ Due: ____
