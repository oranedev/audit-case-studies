# Five-Question Seam Specification

To keep the privacy and AI governance audit focused on high-leverage failure modes rather than generic checklists, the system was triaged across **five operational seams** where clinical AI systems most commonly leak data or fail regulatory scrutiny under Ontario PHIPA, PIPEDA, and NIST AI RMF.

---

## Seam 1: Retention & TTL Enforcement
**Audit Question**: *Where do clinical inputs, AI drafts, clinician edits, and account records live, and what mechanically deletes them when their purpose expires?*

- **Current State (Verified)**:
  - Workstation-local drafts and clinician revisions are stored in the companion app's local lifecycle state, scoped by practice/database and patient lock (`PR #18`).
  - Cloud PostgreSQL stores sanitized plan generation records and account/billing state; Stripe stores billing metadata separately from clinical payloads.
- **Identified Gap**:
  - No automated background retention/purge cron job currently enforces hard TTLs on historical cloud plan records or stale local draft artifacts.
- **Target Control**:
  - Implement configurable, automated TTL purge jobs for cloud PostgreSQL records and local draft caches, aligned with clinic HIC retention schedules and documented in the [Remediation Backlog](../evidence/remediation-backlog.md).

---

## Seam 2: Consent, Notice & Cross-Border Transparency
**Audit Question**: *Are clinicians and clinics informed about what data leaves the clinic, which external LLM sub-processors receive it, and what patient notice/consent obligations remain with the Health Information Custodian (HIC)?*

- **Current State (Verified)**:
  - Architecture minimizes cloud egress to de-identified clinical inputs rather than direct patient identifiers, reducing exposure at the external LLM boundary.
  - Billing (Stripe) and identity (Auth0) are cleanly separated from clinical inference payloads.
- **Identified Gap**:
  - Sub-processor disclosure matrix, clinic-facing HIC responsibility notices, and executed vendor DPAs/BAAs (including zero-data-retention commitments from hosted LLM providers) are not yet finalized.
- **Target Control**:
  - Publish a clinic-facing data-handling and sub-processor disclosure package; execute vendor DPAs/BAAs and verify zero-data-retention API tiers before onboarding production clinics.

---

## Seam 3: Fail-Closed Security & Clinical Output Boundaries
**Audit Question**: *If configuration is missing, an external model hallucinates malformed output, or a clinician switches patients mid-review, does the system halt safely or fail open?*

- **Current State (Verified)**:
  - **Backend Security (`PR #16`)**: Production mode fails closed if auth or admin key settings are missing; admin key comparison uses UTF-8 constant-time comparison; CORS enforces an explicit allowlist and rejects wildcards.
  - **AI Output Validation (`PR #18`)**: Failed or schema-invalid model outputs are rejected before draft persistence rather than saved as partial clinical plans.
  - **Clinician Review Safety (`PR #17`, `PR #18`)**: Practice/database-scoped patient locks prevent cross-patient contamination; editing an AI draft or re-selecting a patient automatically invalidates prior approval; PMS write-back is disabled by default.
- **Identified Gap**:
  - Web-application interface parity with the companion app's strict review lifecycle and approval gates has not yet been fully audited.
- **Target Control**:
  - Enforce identical fail-closed approval and draft-immutability invariants across any web-based review surfaces prior to enabling multi-channel clinical use.

---

## Seam 4: Data Subject Access, Correction & Deletion (DSAR / HIC Rights)
**Audit Question**: *If a clinic offboards or a patient exercises PHIPA/PIPEDA access or correction rights, can the platform locate, export, or purge all associated records deterministically?*

- **Current State (Verified)**:
  - Because direct patient identifiers stay inside the local PMS, patient-level DSAR fulfillment primarily remains within the clinic's existing PMS workflow.
  - Clinician edits are tracked as explicit revisions separate from immutable AI drafts (`PR #18`), supporting provenance traceability during clinical record audits.
- **Identified Gap**:
  - No self-service or automated clinic offboarding / account-deletion runbook currently orchestrates synchronized deletion across PostgreSQL, Auth0, and local companion caches.
- **Target Control**:
  - Define and test an end-to-end clinic offboarding and DSAR deletion runbook covering cloud PostgreSQL, Auth0 identities, Stripe retention boundaries, and local companion storage.

---

## Seam 5: Log Hygiene & Diagnostic Containment
**Audit Question**: *Can an uncaught exception, JSON parse failure, or verbose debug setting inadvertently spill raw clinician identifiers or clinical payloads into centralized logs?*

- **Current State (Verified)**:
  - **Log Hygiene (`PR #16`)**: Backend honors configured `LOG_LEVEL`; raw identity fields (`auth0_sub`, `email`) and clinical payload diagnostics are stripped from log output; JSON parsing errors log payload length only rather than raw request/response bodies; automated regression tests guard these invariants.
- **Identified Gap**:
  - Third-party infrastructure logs (reverse proxy, container runtime, or crash-reporting hooks) and optional local file exports (`PR #17`) require operational SOPs to ensure diagnostic dumps do not bypass application-layer log hygiene.
- **Target Control**:
  - Document infrastructure log-redaction rules and clinic workstation guidance for handling optional exported plan files.
