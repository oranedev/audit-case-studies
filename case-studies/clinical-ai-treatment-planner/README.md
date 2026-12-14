# Clinical AI Treatment Planner — Privacy, Security & AI Governance Audit

> **Public-Boundary Notice**: This case study documents an anonymized technical privacy, security, and AI governance audit of a private clinical treatment-plan generator (`treatment-plans-generator`). No proprietary source code, internal prompts, database schemas, client identifiers, secrets, or Personal Health Information (PHI) are included.

## 1. System Overview (Anonymized Architecture)

The audited system generates structured dental treatment plans using hosted multi-LLM inference, paired with a workstation-local Practice Management System (PMS) companion application:

- **Workstation-Local Companion App**: Runs inside the dental clinic network alongside the local Practice Management System (PMS) database. Reads selected patient clinical context, strips direct patient identifiers prior to egress, displays generated drafts in a read-only/clinician-gated review UI, and keeps PMS write-back disabled by default.
- **Cloud API Backend**: FastAPI service handling authenticated clinician requests, fail-closed request/response schema validation, usage metering, and orchestration of hosted LLM providers.
- **Persistence & Identity Stack**: PostgreSQL database (application state and sanitized clinical plan metadata), Auth0 (clinician authentication and RBAC), and Stripe (clinic subscription billing).
- **Hosted Multi-LLM Inference Layer**: External foundation model APIs invoked with de-identified clinical inputs to draft structured treatment-plan options.

## 2. Regulatory & Governance Scope

This technical audit evaluated architectural trust boundaries, data minimization controls, security hardening, and human-in-the-loop (HITL) clinical safety gates against:

| Framework / Statute | Focus Areas Evaluated |
| :--- | :--- |
| **Ontario PHIPA** *(Personal Health Information Protection Act)* | Health Information Custodian (HIC) vs. electronic service provider boundaries, workstation-local de-identification before cloud egress, safeguard obligations, auditability, and retention/disposal seams. |
| **Federal PIPEDA** *(Personal Information Protection and Electronic Documents Act)* | Consent and purpose limitation for clinician/clinic account data, cross-border / third-party processor transparency, safeguards, and access/deletion (DSAR) workflows. |
| **NIST AI RMF (1.0)** | *Govern*, *Map*, *Measure*, and *Manage* functions—specifically fail-closed output validation, provenance separation between AI drafts and clinician edits, and human oversight gates. |
| **ISO/IEC 42001** *(AI Management System)* | Lifecycle traceability of AI-assisted clinical outputs, change-triggered approval invalidation, and clear boundary documentation between verified technical controls and organizational/legal obligations. |

## 3. Audit Artifacts

| Document | Purpose |
| :--- | :--- |
| [Data Flow & Anonymization Map](docs/data-flow-anonymization-map.md) | End-to-end Mermaid trust-boundary diagram and 5-column stage-by-stage control matrix. |
| [Five-Question Seam Specification](docs/five-question-seam-spec.md) | Triage across five critical privacy/governance seams: retention TTLs, consent/notice, fail-closed boundaries, DSAR/deletion, and log hygiene. |
| [Claim Boundaries](docs/claim-boundaries.md) | Explicit separation of verified technical controls vs. uncertified legal, operational, and vendor-contractual items. |
| [PR Evidence Log](evidence/pr-evidence-log.md) | Sanitized verification record for `PR #16`, `PR #17`, and `PR #18`. |
| [Remediation Backlog](evidence/remediation-backlog.md) | Prioritized open technical and governance gaps remaining prior to clinical production launch. |

## 4. Redacted Engineering Milestones (PR Summary)

Because the underlying repository is private, pull requests are referenced by redacted numeric IDs with direct confidentiality-boundary notes and sanitized summaries.

| PR ID | Milestone | Status | Primary Governance & Security Outcome | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **PR #16** | Fail-Closed Security & Log Hygiene | Verified (Audit Remediation) | Enforced fail-closed production auth and admin key checks (UTF-8 constant-time comparison), strict CORS allowlist (wildcard rejection), `LOG_LEVEL` enforcement, identity/payload log stripping, length-only JSON error logging, and regression tests. | PR #16 (Private repo — redacted under confidentiality agreement; [sanitized summary](evidence/pr-evidence-log.md#pr-16--fail-closed-security--log-hygiene)) |
| **PR #17** | Read-Only Clinical Plan Review Window & Roadmap | Merged | Introduced versioned presentation model, read-only local desktop review UI, optional local file export, and staged delivery gates separating viewing from PMS write-back. | PR #17 (Private repo — redacted under confidentiality agreement; [sanitized summary](evidence/pr-evidence-log.md#pr-17--read-only-clinical-plan-review-window--roadmap)) |
| **PR #18** | Local Clinician Review Lifecycle & Approval Gates | Merged | Added practice/database-scoped patient locks, immutable AI draft vs. clinician-edited revision tracking, automatic approval invalidation on edit or patient re-selection, pre-persistence rejection of failed model outputs, and write-back disabled by default. | PR #18 (Private repo — redacted under confidentiality agreement; [sanitized summary](evidence/pr-evidence-log.md#pr-18--local-clinician-review-lifecycle--approval-gates)) |

## 5. Key Takeaways & Honest Status

- **Implemented & Verified**: Significant risk reduction at the technical boundary—direct patient identifiers are stripped locally before cloud egress, production security checks fail closed, application logs omit raw identity and clinical payloads, and clinician approval gates prevent unreviewed AI drafts from being treated as finalized care plans.
- **Not Yet Claimed**: This audit does **not** certify legal PHIPA/PIPEDA compliance, formal statistical de-identification (re-identification risk assessment), live PMS production validation, or executed vendor Data Processing Agreements / Business Associate Agreements (DPAs/BAAs). See [docs/claim-boundaries.md](docs/claim-boundaries.md) and [evidence/remediation-backlog.md](evidence/remediation-backlog.md) for open prerequisites.
