# AWS Foundations Discovery Questionnaire

Purpose: collect the minimum information required to design and deliver an AWS landing zone.
This is intentionally practical and biased toward decisions that affect foundations.

---

## 1) Business context
- What are the top 3 drivers? (speed, cost, compliance, security, resilience, migration, etc.)
- What is the desired timeline? Any immovable deadlines?
- Who owns decisions? (Platform, Security, Infra, App leads)
- Which teams will consume the landing zone first?

## 2) Current state (if AWS already exists)
- Do you already have AWS Organizations? How many accounts?
- Any existing Control Tower landing zone?
- Any existing network backbone (TGW, Cloud WAN, peering mesh)?
- Any existing CI/CD for Terraform/IaC? (tools, branching model, approvals)
- Any production workloads currently running? Where?

## 3) Scope & scale assumptions
- Expected number of accounts in 12 months / 24 months?
- Regions required now, and likely later?
- Environments required (prod/nonprod/sandbox/dev)?
- Any multi-region requirements (active/active, DR RTO/RPO targets)?
- Any M&A / multiple orgs / multiple AWS partitions considerations?

## 4) Identity & access
- What is the corporate identity provider? (Okta, Azure AD, Google, Ping, etc.)
- Is SSO mandatory from day 1?
- Do you need MFA requirements beyond standard IdP policies?
- Who needs elevated access? (platform/security/network)
- What is the desired posture for prod changes:
  - humans allowed to write in prod, or prefer CI/CD roles only?
- Break-glass expectations:
  - who can use it, how approvals work, where credentials live?

## 5) Compliance & data classification
- Any compliance frameworks? (SOC2, ISO 27001, PCI, HIPAA, GDPR requirements, etc.)
- Data classification categories and constraints (PII, PHI, financial, etc.)
- Data residency constraints (EU-only, specific countries/regions)?
- Required evidence retention periods (logs, configs, audit trails)?
- Encryption requirements (KMS keys, key ownership model, BYOK if relevant)?

## 6) Logging, audit, and security tooling
- Central logging requirements: where should evidence live?
- SIEM in place? (Splunk, Sentinel, Elastic, etc.) Required integrations?
- Security services preferences: GuardDuty/Security Hub/Detective?
- Alerting workflow: pager/ticket/email? Who receives what?
- Config requirements: org-wide vs selected accounts?

## 7) Networking & connectivity
- Hybrid connectivity: on-prem? existing VPN/DX? planned?
- SD-WAN vendor or connectivity architecture?
- DNS situation:
  - private DNS domains to integrate?
  - split-horizon or conditional forwarding requirements?
- Egress strategy preference:
  - local egress per VPC vs centralized egress/inspection?
- Segmentation requirements:
  - prod vs nonprod isolation
  - shared services reachability
  - restricted zones (e.g., data zone) separation

## 8) Workload platform assumptions
- Do you plan to run Kubernetes (EKS)? If yes:
  - multi-cluster / multi-region?
  - GitOps expectations?
- Standard runtime patterns (ECS, Lambda, EKS, EC2)?
- Secrets management preferences (Secrets Manager, Vault, etc.)
- Container registry approach (ECR centralized vs per account)?

(These influence foundations decisions like network, IAM boundaries and endpoint strategy.)

## 9) Guardrails and governance preferences
- Desired balance: “move fast” vs “tight controls”?
- Region allowlist: which regions are approved?
- Budgeting/showback needs:
  - mandatory cost allocation tags?
  - budgets and alerts per account?
- Exception process:
  - who can approve deviations?
  - expected SLA for exceptions?
  - time-bound vs permanent?

## 10) Delivery & operating model
- Who will own day-2 operations after handover?
- Do you have an on-call / incident process?
- Change management expectations:
  - CAB required or lightweight PR approvals?
- Documentation expectations and preferred format
- Training/enablement needs (workshops, recorded walkthroughs)

## 11) “Red flags” / constraints checklist
- Any known political constraints? (teams that must own certain parts)
- Any banned tools or required vendor tooling?
- Any constraints on using AWS managed services?
- Any “must keep” legacy patterns?

## Outputs produced from this questionnaire
- Target architecture + decisions (ADRs)
- Account/OU model + connectivity matrix
- Logging/audit baseline + retention plan
- Guardrails baseline + exception workflow
- Phased delivery plan and backlog

---

## Pre-flight: artifacts to request (before workshops)
Ask for these upfront to reduce guesswork and speed up decisions.

### AWS inventory (current state)
- AWS Organizations:
  - list of accounts + names + emails + current OU placement
  - delegated admin configuration (if any)
- Control Tower status:
  - is it enabled? landing zone version? guardrails currently enabled?
- Regions currently in use (and any that must be blocked)
- Existing network topology:
  - TGW / Cloud WAN usage (if any)
  - VPC list with CIDRs (especially shared services / prod)
  - peering/VPN/DX attachments overview
- Logging/audit setup:
  - CloudTrail configuration (org trail vs per-account)
  - log destinations (S3 buckets/accounts) + retention
  - Config status (enabled where?)

### Identity & access
- Identity provider details (Azure AD/Okta/etc.) and SSO requirements
- Current IAM posture:
  - existence of IAM users/access keys
  - admin role patterns used today
- Any existing permission set / role mapping if Identity Center exists

### Security & compliance
- Security baseline docs/policies (if they exist)
- Required retention periods and compliance constraints
- SIEM/tooling overview and desired integrations

### Delivery constraints
- Preferred IaC tooling and repo standards (Terraform, wrappers, policy tools)
- Environments and naming conventions used internally
- Change approval expectations (PR approvals, CAB, release windows)
- Key stakeholders and workshop attendees (names/roles)

### Access needed for discovery
- Read-only access (preferred) to:
  - Organizations, CloudTrail, IAM Identity Center, Network Manager (if used),
    VPC/TGW resources, and core security services
- Agreement on how findings and sensitive details are documented/shared
