# Networking Overview (Foundations)

This document defines networking foundations for a multi-account AWS landing zone.
It is intentionally opinionated and focuses on scalable patterns.

## Goals
- Enable workload teams to build VPCs safely with predictable connectivity
- Provide shared services (DNS, endpoints, egress) without copy/paste per account
- Keep blast radius and troubleshooting boundaries clear

## Core pattern: Hub & Spoke (typical enterprise default)

### Concept
- A dedicated **Network account** owns the shared backbone:
  - Transit Gateway (TGW)
  - shared routing and segmentation constructs
  - centralized DNS resolver endpoints (if used)
  - optional centralized egress/inspection

- Workload accounts create their own VPCs (“spokes”) and attach to TGW.

### Why this pattern
- Scales across many accounts
- Keeps shared connectivity primitives owned by the platform team
- Supports segmentation (prod/nonprod, shared services, restricted zones)

## Segmentation model (simple and effective)
Define connectivity domains early (example):
- **shared-services**
- **workloads-nonprod**
- **workloads-prod**
- **security-tooling**
- **sandbox** (often isolated)

Implement segmentation via:
- TGW route tables + attachments
- explicit allow connectivity matrix (documented)

## DNS strategy (recommended default)
Pick one and document it. Common enterprise choices:

### Option A: Route 53 Resolver centralized in Shared Services
- Inbound/outbound resolver endpoints live in a shared services VPC
- Workloads forward to central resolvers for on-prem or shared domains
- Central place to manage conditional forwarders

### Option B: Local resolver per VPC (minimal)
- Less shared infra
- Harder to manage at scale when on-prem/private DNS appears

Most orgs end up with Option A once hybrid DNS needs exist.

## VPC Endpoints strategy (PrivateLink)
Baseline guidance:
- Use gateway endpoints first (S3/DynamoDB) where applicable
- Add interface endpoints selectively for commonly used services
- Prefer enabling endpoints in shared subnets with consistent policy

Document:
- which endpoints are “baseline” vs “on-demand”
- policy strategy (restricting to org/accounts)

## Egress strategy (choose intentionally)
### Option 1: Local egress per VPC (simplest)
- Each VPC has NAT/IGW as needed
- Fast for teams, but less centralized governance

### Option 2: Centralized egress (enterprise control)
- Central NAT / firewall / inspection in Network account
- Workloads route 0.0.0.0/0 via TGW
- Better control, more complexity

If clients have compliance requirements, Option 2 is common.

## Connectivity to on-prem / other clouds (interface only)
This repo defines the interface but not the full design:
- VPN / Direct Connect terminates in the Network account
- Routes are propagated/controlled via TGW route tables
- DNS forwarding integrated via Resolver endpoints

## Guardrails / invariants
- Workloads cannot create org-wide peering without platform approval
- Regions are restricted by SCPs
- Baseline tagging and ownership applies to VPCs and attachments
- Logging for network primitives is enabled (VPC Flow Logs where required)

## What belongs in the implementation repo
Concrete Terraform modules and examples belong in:
- `aws-network-hub-spoke-reference` (TGW, DNS resolver, endpoint patterns)
This blueprint defines the pattern and the decision points.

## Connectivity matrix (segmentation intent)

This table describes the *intended* connectivity between network segments. Treat this as the source of truth.
Implementation (TGW route tables or Cloud WAN segments) must reflect this.

Legend:
- ✅ Allowed by default
- 🚫 Denied by default
- ⚠️ Allowed only via explicit approved paths (e.g., through shared services, proxy, or inspection)

| From \ To | Shared Services | Workloads NonProd | Workloads Prod | Security Tooling | Sandbox | Internet Egress |
|---|---:|---:|---:|---:|---:|---:|
| **Shared Services** | ✅ | ✅ | ✅ | ⚠️ | 🚫 | ✅ |
| **Workloads NonProd** | ✅ | ✅ | 🚫 | ⚠️ | 🚫 | ✅ |
| **Workloads Prod** | ✅ | 🚫 | ✅ | ⚠️ | 🚫 | ✅ |
| **Security Tooling** | ⚠️ | ⚠️ | ⚠️ | ✅ | 🚫 | ⚠️ |
| **Sandbox** | 🚫 | 🚫 | 🚫 | 🚫 | ✅ | ⚠️ |

### Notes / interpretation
- **Prod ↔ NonProd:** denied to prevent accidental lateral movement and data bleed.
- **Security Tooling:** generally *observes* and *ingests logs*; avoid broad east-west access.
- **Sandbox:** isolate heavily; allow internet egress only if required (often with strict controls).
- **Internet Egress:** can be **local** per VPC or **centralized** via Network account. Keep intent constant.

### Implementation mapping
- TGW model: each segment maps to a TGW route table (or set of route tables) with controlled propagation.
- Cloud WAN model: each segment maps to a Cloud WAN segment; segment actions define allowed cross-segment paths.

