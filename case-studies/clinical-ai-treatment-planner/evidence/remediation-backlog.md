# Prioritized Remediation Backlog

This backlog tracks the open technical, operational, and legal governance gaps identified during the `treatment-plans-generator` audit. Items are prioritized by regulatory and clinical safety impact prior to broad production clinic onboarding.

## Priority Legend
- **P0 (Pre-Production Blocker)**: Must be closed before onboarding live clinics with real patient workflows.
- **P1 (Early Pilot / Scaling Requirement)**: Required before expanding beyond tightly supervised pilot clinics.
- **P2 (Hardening & Continuous Governance)**: Ongoing operational maturity and enterprise readiness.

---

## Open Gaps Register

| ID | Priority | Category | Gap Description | Target Remediation | Linked Seam / Boundary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GAP-01** | **P0** | Legal & Vendor Governance | Vendor DPAs, BAAs, and written zero-data-retention (ZDR) / non-training confirmations with hosted LLM providers and cloud sub-processors are not yet executed and archived. | Execute DPAs/BAAs for all external LLM, IdP (Auth0), and cloud infrastructure vendors; verify enterprise ZDR API tiers are active. | [Claim Boundaries](../docs/claim-boundaries.md), [Seam 2](../docs/five-question-seam-spec.md) |
| **GAP-02** | **P0** | Privacy / De-Identification | Direct identifiers are stripped locally, but free-text clinical notes can still carry indirect/quasi-identifiers; no formal legal or statistical re-identification risk assessment has been completed. | Conduct a formal de-identification review aligned with Ontario IPC guidance and evaluate automated pre-egress scrubbing/warnings for free-text clinical fields. | [Data Flow Map](../docs/data-flow-anonymization-map.md), [Claim Boundaries](../docs/claim-boundaries.md) |
| **GAP-03** | **P0** | Data Lifecycle | No automated retention/TTL purge cron job enforces expiration of historical sanitized plan records in PostgreSQL or stale draft caches on local clinic workstations. | Implement scheduled TTL purge jobs (configurable per clinic/HIC policy) with audit logging of purge executions and automated tests. | [Seam 1](../docs/five-question-seam-spec.md) |
| **GAP-04** | **P1** | Application Parity | Clinician review lifecycle controls (immutable AI draft vs. clinician revision, automatic approval invalidation, patient locks) are verified in the local companion app (`PR #17`, `PR #18`) but not yet verified for parity in web-app review surfaces. | Audit web-app clinical review flows and enforce identical fail-closed approval and draft-immutability invariants with regression tests. | [Seam 3](../docs/five-question-seam-spec.md), [PR Evidence Log](pr-evidence-log.md) |
| **GAP-05** | **P1** | Clinical Operations | Companion app read-only extraction and staged review gates have not yet been validated across heterogeneous live production PMS versions and clinic network configurations. | Run a controlled pilot against backed-up test clinic PMS instances; keep automated PMS write-back disabled until rollback and schema-compatibility tests pass. | [Data Flow Map](../docs/data-flow-anonymization-map.md), [Claim Boundaries](../docs/claim-boundaries.md) |
| **GAP-06** | **P1** | DSAR & Offboarding | No tested end-to-end runbook coordinates deterministic clinic offboarding and account deletion across PostgreSQL, Auth0, Stripe retention boundaries, and local companion storage. | Author and dry-run a clinic offboarding & DSAR deletion runbook verifying zero orphaned account or plan records. | [Seam 4](../docs/five-question-seam-spec.md) |
| **GAP-07** | **P2** | Infrastructure & Endpoint Hygiene | Application logs are hardened (`PR #16`), but infrastructure-layer logs (reverse proxy, container stdout, crash telemetry) and optional local exported files (`PR #17`) lack formal clinic/ops SOPs. | Document infrastructure log-redaction rules (strip request bodies and auth headers at proxy) and publish workstation handling guidance for optional exported plan files. | [Seam 5](../docs/five-question-seam-spec.md) |
| **GAP-08** | **P2** | Notice & Transparency | Clinic-facing HIC responsibility package and sub-processor disclosure notice are not yet finalized for clinic onboarding. | Publish a plain-language clinic onboarding privacy notice detailing local vs. cloud data boundaries and external LLM sub-processors. | [Seam 2](../docs/five-question-seam-spec.md) |
