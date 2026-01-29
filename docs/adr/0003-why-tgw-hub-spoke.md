# ADR-0003: Default to TGW hub/spoke; use Cloud WAN when a global backbone is required

## Status
Accepted

## Context
As the number of accounts, VPCs and regions grows, connectivity needs become harder to manage:
- peering sprawl and inconsistent routing
- unclear segmentation boundaries (prod vs nonprod vs shared services)
- operational risk from ad-hoc route changes
- difficulty standardizing hybrid connectivity patterns

We need a baseline model that:
- is widely understood and low-risk to operate
- scales across many accounts within a region
- supports segmentation and centralized/shared services patterns
- has a credible upgrade path if global, multi-region networking becomes first-class

## Decision
### Default (baseline): Transit Gateway (TGW) hub/spoke per region
Use a hub/spoke model with TGW owned by the Network account:
- workload VPCs attach as spokes (cross-account)
- segmentation is enforced via TGW route tables and attachment associations/propagations
- shared services (DNS, endpoints strategy, egress patterns) are anchored in Network/Shared Services accounts

### Upgrade (enterprise/global): AWS Cloud WAN when a global backbone is a requirement
Adopt Cloud WAN when the client requires a centrally managed, policy-driven **multi-region** backbone with consistent segmentation and routing intent expressed at a global level.

## Rationale

### Why TGW hub/spoke is the default
- Mature, widely adopted pattern; most engineers can operate it safely
- Excellent fit for “foundations first” (account model + identity + logging + baseline network)
- Strong regional scalability and clear ownership model (Network account)
- Lower change risk and simpler troubleshooting compared to introducing global policy layers early

### Why Cloud WAN is positioned as the upgrade
Cloud WAN becomes the better choice when networking is explicitly a **global product**:
- multiple regions are first-class from day 1 (not “later”)
- you need a single policy model for segmentation/routing across regions
- large attachment scale makes per-region TGW operational overhead high
- hybrid / SD-WAN style integration is a core requirement
- the org wants consistent global network governance and visibility

## Decision criteria (choose Cloud WAN from day 1 if true)
Choose Cloud WAN immediately if **any** of these apply:
- Multi-region is mandatory at launch (e.g., active/active or strong DR posture across regions)
- Central policy-driven segmentation is required (org-level networking governance)
- Many accounts/VPCs/attachments expected quickly (scale + operational simplicity)
- Hybrid connectivity is a major part of the architecture from the start

Otherwise, start with TGW hub/spoke and keep the design Cloud WAN-compatible.

## Consequences

### Positive
- Clear baseline that most teams can implement and operate quickly
- Consistent cross-account connectivity pattern aligned to landing zone ownership
- Provides a pragmatic “start now” path without blocking on global network complexity
- Leaves room to upgrade when requirements justify it

### Tradeoffs
- TGW route-table management can become complex at large scale or across many regions
- Global consistency across regions requires additional governance and patterns
- Migrating to a global backbone later requires planning (addressed below)

## Migration / interoperability notes
This blueprint treats TGW hub/spoke as compatible with a future Cloud WAN adoption:
- keep segmentation intent documented (connectivity matrix) independent of implementation
- standardize attachment naming and account/VPC roles
- avoid bespoke per-workload peering patterns that create long-term coupling
- when requirements justify it, adopt Cloud WAN and transition region by region

## Related docs
- Networking overview: `docs/60-networking-overview.md`
- Account model and ownership: `docs/20-account-ou-model.md`
- Guardrails and change control: `docs/50-guardrails-scp.md`, `docs/80-operating-model.md`
