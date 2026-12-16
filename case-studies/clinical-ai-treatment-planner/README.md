# Clinical AI treatment planner: privacy, security, and AI governance audit

> **Public-Boundary Notice**: This case study documents an anonymized technical privacy, security, and AI governance audit of a private clinical treatment-plan generator (`treatment-plans-generator`). It contains no proprietary source code, internal prompts, database schemas, client identifiers, secrets, or Personal Health Information (PHI).

## What the clinic gets from this audit

Dental clinics use this tool to draft treatment plans with AI while keeping patient records safe under Ontario PHIPA and federal PIPEDA. This audit found concrete privacy and clinical-safety risks before broad clinic rollout, verified fixes in code, and laid out the remaining steps needed before live production use.

### How the clinic already benefited from the review

- Direct patient identity stays inside the clinic. The local desktop companion strips names, dates of birth, and chart numbers before sending clinical context to the cloud.
- Server logs no longer leak clinician or clinical data (`PR #16`). The backend honors `LOG_LEVEL`, strips `auth0_sub` and `email` from logs, and logs only payload length when JSON parsing fails.
- Security checks stop the app instead of running open (`PR #16`). Production auth and admin key checks fail closed with UTF-8 constant-time comparison, and CORS blocks wildcard origins.
- Dentists stay in full control of every care plan (`PR #17`, `PR #18`). Clinicians review AI drafts in a local read-only window locked to one clinic database and one patient.
- AI drafts and clinician edits never blur together (`PR #18`). The app saves the AI draft separately from clinician edits and clears approval on any edit or patient switch. It also rejects failed model outputs before saving and keeps automatic PMS write-back off by default.

### How the clinic will benefit as open items close

- Signed vendor privacy protections (`GAP-01`). Executing DPAs/BAAs and confirming zero-data-retention API terms with external LLM providers protects the clinic before live patient onboarding.
- Automatic data cleanup (`GAP-03`). Scheduled retention jobs will delete old cloud plan records and stale local drafts on the clinic's retention schedule.
- Verified real-world clinical safety (`GAP-02`, `GAP-04`, `GAP-05`). Completing a formal free-text de-identification review, matching approval gates in any web UI, and testing against backed-up clinic PMS databases will give clinics clear legal and operational guardrails.

## System overview

The audited system drafts structured dental treatment plans using hosted multi-LLM inference and a workstation-local Practice Management System (PMS) companion app.

- Workstation-local companion app: Runs inside the dental clinic network beside the local PMS database. It reads selected clinical context, strips direct patient identifiers before cloud egress, shows drafts in a clinician-gated review UI, and keeps PMS write-back off by default.
- Cloud API backend: A FastAPI service that handles authenticated clinician requests, fail-closed request and response schema validation, usage metering, and multi-LLM orchestration.
- Persistence and identity stack: PostgreSQL for application state and sanitized plan metadata, Auth0 for clinician authentication and RBAC, and Stripe for clinic subscription billing.
- Hosted multi-LLM inference layer: External model APIs called with de-identified clinical inputs to draft structured treatment-plan options.

## Regulatory and governance scope

This technical audit checked architectural trust boundaries, data minimization controls, security hardening, and human-in-the-loop (HITL) clinical safety gates against four frameworks.

| Framework or statute | Focus areas evaluated |
| :--- | :--- |
| Ontario PHIPA (Personal Health Information Protection Act) | Health Information Custodian (HIC) vs. electronic service provider boundaries, workstation-local de-identification before cloud egress, safeguards, auditability, and retention seams. |
| Federal PIPEDA (Personal Information Protection and Electronic Documents Act) | Consent and purpose limitation for clinician and clinic account data, third-party processor transparency, safeguards, and access or deletion (DSAR) workflows. |
| NIST AI RMF (1.0) | Govern, Map, Measure, and Manage functions, covering fail-closed output validation, separation of AI drafts from clinician edits, and human oversight gates. |
| ISO/IEC 42001 (AI Management System) | Lifecycle traceability of AI-assisted clinical outputs, automatic approval invalidation on edits, and honest boundaries between verified code controls and legal obligations. |

## Audit artifacts

| Document | Purpose |
| :--- | :--- |
| [Data Flow & Anonymization Map](docs/data-flow-anonymization-map.md) | End-to-end Mermaid trust-boundary diagram and 5-column stage-by-stage control matrix. |
| [Five-Question Seam Specification](docs/five-question-seam-spec.md) | Triage across five privacy and governance seams: retention TTLs, consent and notice, fail-closed boundaries, DSAR and offboarding, and log hygiene. |
| [Claim Boundaries](docs/claim-boundaries.md) | Clear separation between verified technical controls and uncertified legal, operational, or vendor items. |
| [PR Evidence Log](evidence/pr-evidence-log.md) | Sanitized verification record for `PR #16`, `PR #17`, and `PR #18`. |
| [Remediation Backlog](evidence/remediation-backlog.md) | Prioritized open technical and governance gaps remaining before clinical production launch. |

## Redacted engineering milestones

Because the underlying repository is private, this log references pull requests by numeric ID with direct confidentiality-boundary notes and sanitized summaries.

| PR ID | Milestone | Status | Primary governance and security outcome | Reference |
| :--- | :--- | :--- | :--- | :--- |
| PR #16 | Fail-Closed Security & Log Hygiene | Verified (Audit Remediation) | Added fail-closed production auth and admin key checks with UTF-8 constant-time comparison, strict CORS allowlist rejecting wildcards, `LOG_LEVEL` enforcement, identity and payload log stripping, length-only JSON error logging, and regression tests. | PR #16 (Private repo, redacted under confidentiality agreement. See [sanitized summary](evidence/pr-evidence-log.md#pr-16--fail-closed-security--log-hygiene)) |
| PR #17 | Read-Only Clinical Plan Review Window & Roadmap | Merged | Added a versioned presentation model, a read-only local desktop review UI, optional local file export, and staged delivery gates separating review from PMS write-back. | PR #17 (Private repo, redacted under confidentiality agreement. See [sanitized summary](evidence/pr-evidence-log.md#pr-17--read-only-clinical-plan-review-window--roadmap)) |
| PR #18 | Local Clinician Review Lifecycle & Approval Gates | Merged | Added practice and database-scoped patient locks, separate tracking of immutable AI drafts vs. clinician edits, automatic approval invalidation on edit or patient re-selection, rejection of failed model outputs before draft persistence, and write-back disabled by default. | PR #18 (Private repo, redacted under confidentiality agreement. See [sanitized summary](evidence/pr-evidence-log.md#pr-18--local-clinician-review-lifecycle--approval-gates)) |

## Claim boundaries

- Verified in code and tests: The local companion strips direct patient identifiers before cloud egress. Production security checks fail closed. Application logs omit raw identity and clinical payloads. Clinician approval gates stop unreviewed AI drafts from acting as finalized care plans.
- Not yet claimed: This audit does not certify legal PHIPA or PIPEDA compliance, formal statistical de-identification, live PMS production validation, or executed vendor DPAs/BAAs. See [docs/claim-boundaries.md](docs/claim-boundaries.md) and [evidence/remediation-backlog.md](evidence/remediation-backlog.md) for open prerequisites.
