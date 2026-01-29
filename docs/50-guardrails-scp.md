# Guardrails (SCP) Baseline

This document defines an opinionated baseline set of AWS Organizations Service Control Policies (SCPs)
to protect AWS foundations and reduce common failure modes.

SCPs are not a replacement for IAM. They are an **org-level safety net** that limits what principals
_can ever do_ inside accounts/OUs, regardless of local IAM policy.

## Goals
- Protect the landing zone invariants (logging, identity, baseline security)
- Reduce blast radius (region restrictions, prevention of destructive actions in key accounts)
- Provide consistent constraints across accounts with minimal per-team variance

## Principles
- **Start small, expand intentionally.**
- **Target OUs**, not individual accounts, unless there is a specific exception.
- Prefer **deny-by-exception** for high-risk actions (e.g., disabling CloudTrail).
- Don’t overuse SCPs as a “policy dumping ground”. Keep them few, readable and documented.

## Recommended OU mapping
- **Security OU**: strictest. Protect evidence and security tooling.
- **Infrastructure OU** (Network / Shared Services): strict. Protect network and shared primitives.
- **Workloads/Prod OU**: strict-ish. Focus on logging, regions, public exposure and IAM escalation.
- **Workloads/NonProd OU**: similar but slightly more permissive.
- **Sandbox OU**: strict constraints + budget guardrails (often strongest region restrictions).

## Baseline guardrails (high signal)

Below, each guardrail has:
- **Intent**: what it prevents
- **Where to apply**: suggested OU scope
- **Tradeoffs**: what can break / what to watch
- **Implementation notes**: how to do it safely

---

## GR-01: Restrict regions (allowed region allowlist)

**Intent**
Prevent accidental usage in unapproved regions (compliance, cost, data residency).

**Where to apply**
- Workloads/Prod, Workloads/NonProd, Sandbox
- Consider Infrastructure OU as well if you want hard consistency

**Tradeoffs**
- Some global services behave differently; ensure exclusions for global endpoints if needed.
- Teams may require a new region; this becomes a governance decision.

**Implementation notes**
- Use an allowlist for your target regions (e.g., `eu-west-1`, `eu-central-1`).
- Exempt services that are global or required for org operations (document exceptions explicitly).

---

## GR-02: Protect CloudTrail (no disabling, no tampering)

**Intent**
Prevent turning off audit logs or modifying trails/buckets/keys in a way that breaks evidence.

**Where to apply**
- Security OU
- Infrastructure OU
- Workloads/Prod and NonProd

**Tradeoffs**
- Engineers doing foundations changes must use an approved pipeline/role.
- Break-glass procedures should cover “CloudTrail is broken” scenarios.

**Implementation notes**
Deny actions such as:
- `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `cloudtrail:UpdateTrail`
- Changes to the destination bucket policy / KMS key policy used for logs (S3/KMS denies)
- Disabling log file validation

You’ll likely need **exceptions** for a very small set of platform roles in the Security/Infra accounts.

---

## GR-03: Protect log archive storage (S3 delete protection / policy hardening)

**Intent**
Make log evidence hard to delete or weaken.

**Where to apply**
- Security OU (Log Archive account)
- Optionally Infrastructure OU if shared logging components exist there

**Tradeoffs**
- Lifecycle, retention and KMS maintenance requires careful role design.
- Break-glass must exist (but audited).

**Implementation notes**
- Deny `s3:DeleteBucket`, `s3:DeleteObject*`, `s3:PutBucketPolicy` on log buckets
  except for dedicated, tightly controlled roles.
- Require `s3:PutObject` to enforce encryption headers when applicable.
- Consider Object Lock / retention (compliance-driven; not always needed).

---

## GR-04: Prevent “root” usage patterns (where possible)

**Intent**
Discourage dangerous account root usage and reduce blast radius.

**Where to apply**
- All OUs (especially Workloads)

**Tradeoffs**
- SCP cannot fully “disable root” and some break-glass workflows may rely on it.
- You should rely primarily on MFA + monitoring/alerts for root usage.

**Implementation notes**
- Focus on detection and alerting: deny is limited here.
- Ensure strong guardrails around creation of access keys and sensitive IAM actions (see GR-07).

---

## GR-05: Block public S3 unless explicitly approved

**Intent**
Prevent accidental public exposure via bucket ACLs/policies.

**Where to apply**
- Workloads/Prod and NonProd
- Sandbox (strongly recommended)
- Consider Infrastructure OU unless you have a known public S3 use case

**Tradeoffs**
- Some legitimate public hosting patterns (static websites) will be blocked.
- Prefer CloudFront + OAC and private buckets instead.

**Implementation notes**
- Deny actions that set public ACLs or public bucket policies.
- Ensure S3 Block Public Access is enabled org-wide where possible.

---

## GR-06: Control public network exposure (basic guardrail)

**Intent**
Prevent accidental internet exposure through overly permissive security groups or gateways.

**Where to apply**
- Workloads/Prod (strict)
- Workloads/NonProd (recommended)

**Tradeoffs**
- This can be complex to implement perfectly with SCPs.
- Many orgs enforce via IaC policy checks (OPA/Checkov) instead of SCP.

**Implementation notes**
Use SCP only for very coarse constraints (example directions):
- Restrict creation of internet gateways in workload accounts if you centralize egress.
- Restrict certain EC2 networking actions unless done via approved roles/pipelines.

If you cannot make it safe and low-noise, enforce via policy-as-code in CI instead.

---

## GR-07: Prevent IAM privilege escalation primitives in workload accounts

**Intent**
Stop common “become admin” paths.

**Where to apply**
- Workloads/Prod and NonProd
- Sandbox

**Tradeoffs**
- Teams may need limited IAM for workload roles; define a paved path (CI roles, IRSA, etc.)

**Implementation notes**
Deny high-risk actions broadly, allow only via controlled platform roles:
- `iam:CreateUser`, `iam:CreateAccessKey`
- `iam:AttachUserPolicy`, `iam:PutUserPolicy`
- `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`
- `iam:PassRole` except for approved role patterns (this one is important)
- `sts:AssumeRole` into protected roles unless conditions are met

This guardrail is powerful but easy to break teams if you don’t define the intended workflow.

---

## GR-08: Enforce baseline tagging (soft guardrail)

**Intent**
Improve cost allocation and ownership hygiene.

**Where to apply**
- Workloads/Prod and NonProd
- Sandbox

**Tradeoffs**
- Enforcing tags via SCP can be noisy and frustrate teams.
- Consider enforcement via IaC policy checks first; use SCP for critical resources only.

**Implementation notes**
For critical resources (e.g., EC2, EBS, S3), you can require tags at creation
using conditions like `aws:RequestTag/<Key>`.

Start with:
- `owner`, `team`, `environment`, `cost_center`, `data_classification` (example set)

---

## GR-09: Protect Organizations / Control Tower primitives

**Intent**
Prevent accidental modifications to org-level foundations by workload teams.

**Where to apply**
- All OUs except Management/Security as appropriate

**Tradeoffs**
- Platform engineers need a controlled path to make org changes.

**Implementation notes**
Deny:
- `organizations:*` actions outside Management/Security contexts
- Control Tower “setup” level actions outside Platform roles

---

## GR-10: Protect security services baseline (org-wide)

**Intent**
Prevent disabling security tooling that provides detections and posture management.

**Where to apply**
- Workloads/Prod and NonProd
- Infrastructure OU

**Tradeoffs**
- Some services may not be enabled everywhere; tailor to your baseline.

**Implementation notes**
Deny disabling:
- GuardDuty (if org-enabled)
- Security Hub (if org-enabled)
- Config (where required)
- CloudWatch alarms/metric filters that detect logging integrity (if you deploy them)

---

# Minimal starting set (recommended)
If you want a low-risk rollout, start with:
1) Region restrictions (GR-01)
2) CloudTrail protection (GR-02)
3) Log archive protection (GR-03)
4) Organizations/Control Tower protection (GR-09)

Then add IAM escalation (GR-07) once you’ve defined the paved workflows.

# Testing & rollout strategy
- Apply SCPs first to **Sandbox OU** and a **NonProd OU**.
- Observe breakages, capture exceptions, update docs.
- Promote to Prod OU once stable.

Always document:
- Which SCPs apply to which OUs
- Who owns exceptions and how they are requested
- How changes are reviewed (PR-based policy repo recommended)

# Notes on implementation
This blueprint describes guardrail intent. Concrete SCP JSON examples can live here or in a separate repo
(e.g., `org-guardrails-pack`) once the baseline stabilizes.

If you add JSON policies here, keep them:
- small (one intent per policy)
- commented (in docs) with rationale and known exceptions
- versioned with a changelog
