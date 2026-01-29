# Logging & Audit Baseline

This document defines the minimum viable logging/audit architecture for a multi-account AWS Organization.

## Goals
- Centralize audit evidence (who did what, where and when)
- Prevent common failure modes (logging disabled, logs scattered, no retention)
- Enable security investigations without needing admin access to workload accounts

## Core principles
- **Organization-level trails** over per-account trails
- **Centralized storage** in a dedicated Log Archive account
- **Immutable-by-default** posture (retention + limited write access)
- **Delegated administration** where possible (Security/Audit account)

## Accounts involved
- **Log Archive**: owns long-term log storage and retention
- **Security/Audit**: owns detections, investigations and delegated admin for security services
- **Workload accounts**: produce telemetry, do not own the evidence

## What to collect (baseline)

### 1) CloudTrail (mandatory)
- Enable an **organization trail** that captures:
  - management events (read/write)
  - global services events
- Deliver logs to:
  - **S3 in Log Archive** (primary)
  - optionally CloudWatch Logs (for near-real-time detections; see below)

Recommendations:
- multi-region trail enabled
- log file validation enabled
- KMS encryption at rest
- restricted bucket policy (only CloudTrail service + required principals)

### 2) AWS Config (recommended; “as applicable”)
Config can be valuable but cost/volume varies.
- Enable in:
  - core accounts (Security, Network, Shared Services)
  - production workload accounts (often yes)
- Centralize:
  - configuration snapshots and compliance results into Log Archive or Security tooling workflows

Decide explicitly:
- organization-wide config vs selected accounts
- retention period for snapshots

### 3) CloudWatch / Alarm signals (baseline)
At minimum, detect:
- CloudTrail stopped / delivery errors
- changes to CloudTrail / S3 bucket policies / KMS keys
- IAM policy changes, root activity, access key creation (org-wide)
- Guardrail violations (unapproved region attempts, disabling security services)

Send alarms to:
- Security/Audit (pager/email/ticket integration)

## Log destinations and data flows

### Primary: S3 in Log Archive
Why S3:
- cost-effective long retention
- supports immutability controls
- audit-friendly evidence store

S3 hardening checklist (baseline):
- block public access
- bucket policy restricted to services/principals
- versioning enabled
- lifecycle policies (transition to infrequent access / glacier)
- optional object lock (if compliance requires it)
- KMS CMK with strict key policy

### Optional: near-real-time routing
Options include (choose based on client maturity):
- CloudTrail -> CloudWatch Logs -> metric filters/alarms
- Security services (e.g., GuardDuty) centralized via delegated admin
- SIEM ingestion (outside scope here; define interface only)

## Delegated admin & central security services (interfaces)
Where possible, centralize in Security/Audit account using delegated admin:
- GuardDuty (org-wide)
- Security Hub (org-wide)
- IAM Access Analyzer (org-wide)
- Detective (optional)

This blueprint does not prescribe a vendor SIEM; it defines the **minimum evidence pipeline**.

## Retention guidance (practical defaults)
These are defaults; adjust per compliance requirements.

- CloudTrail S3: **12–36 months** (many enterprises choose 12+)
- CloudWatch Logs: **30–90 days** (hot window)
- Config: retention aligned to audit needs and cost constraints

Document the chosen values and why.

## Anti-patterns
- Per-account CloudTrail only (hard to investigate org-wide)
- Logs stored in the same account as the workload
- No retention/lifecycle policies (“we’ll handle it later”)
- Allowing broad delete permissions on log buckets/keys

## Verification & health checks
A landing zone isn’t “done” unless you can prove it stays on.

Minimum monthly checks:
- org trail is enabled and delivering (no delivery errors)
- log archive bucket policies unchanged (or changes reviewed)
- KMS keys active and accessible to services
- alarms for “logging disabled” are functional

## Implementation notes (high level)lets 
This repo is blueprint-focused. Concrete IaC examples may live in:
- `aws-account-vending-machine` (baseline applied per account)
- or a dedicated “org-logging-baseline” implementation repo.

For now, document the desired end state + invariants.
