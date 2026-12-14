# Claim Boundaries

A core principle of this audit is **intellectual honesty**: clearly distinguishing technical controls verified in code and automated tests from legal determinations, vendor agreements, or production validations that have **not** yet been completed.

---

## 1. What Is Verified (Supported by Technical Evidence)

The following technical controls were reviewed in code/architecture and verified through sanitized engineering milestones (`PR #16`, `PR #17`, `PR #18`):

- **Workstation-Local Identity Stripping**: The local companion architecture is designed to strip direct patient identifiers (name, DOB, chart/MRN) inside the clinic network before transmitting clinical context to the cloud backend.
- **Fail-Closed Backend Security Guards (`PR #16`)**:
  - Production authentication guard refuses to run in insecure fallback modes.
  - Admin key verification fails closed and uses UTF-8 constant-time comparison.
  - CORS enforces an explicit allowlist and rejects wildcard (`*`) configurations in production.
- **Application Log Hygiene (`PR #16`)**:
  - `LOG_LEVEL` configuration is honored.
  - Raw identity fields (`auth0_sub`, `email`) and clinical payload contents are stripped from application logs.
  - JSON parsing failures emit length-only diagnostics rather than raw payload snippets.
  - Automated regression tests verify these security and logging invariants.
- **Staged Read-Only Review & Clinician Approval Lifecycle (`PR #17`, `PR #18`)**:
  - Versioned presentation model separates display rendering from raw model output.
  - Local desktop review UI supports read-only inspection and optional local file export.
  - Practice/database-scoped patient locks prevent cross-patient draft attachment.
  - Immutable AI drafts are preserved separately from clinician-edited revisions.
  - Any clinician edit or patient re-selection automatically invalidates prior approval state.
  - Failed or invalid model outputs are rejected before local draft persistence.
  - Automated PMS write-back is disabled by default.

---

## 2. What Is Explicitly NOT Claimed

This audit and repository do **not** claim or certify any of the following:

| Unclaimed Area | Why It Is Outside Current Evidence | Required Path to Closure |
| :--- | :--- | :--- |
| **Formal PHIPA / PIPEDA Legal Compliance Certification** | Technical controls support regulatory alignment, but legal compliance requires counsel review, HIC agreements, and organizational privacy programs. | Independent Canadian healthcare privacy counsel review and HIC Privacy Impact Assessment (PIA). |
| **Formal De-Identification / Re-Identification Risk Determination** | Stripping direct identifiers reduces risk, but free-text clinical narratives can still contain quasi-identifiers (rare procedures, dates, clinician notes). | Formal re-identification risk assessment (e.g., aligned with Ontario IPC de-identification guidelines) and free-text PII/PHI scrubbing evaluation. |
| **Executed Vendor DPAs, BAAs, or Zero-Data-Retention Proofs** | External LLM providers, Auth0, and cloud infrastructure require signed contractual protections and verified enterprise ZDR configurations. | Execute DPAs/BAAs with all sub-processors and archive written ZDR / non-training confirmations. |
| **Live Production PMS Validation** | Companion app controls were verified in controlled test environments, not across heterogeneous live clinic PMS installations and schema versions. | Staged pilot validation with test-clinic PMS backups and rollback verification before enabling any write-back capability. |
| **ISO/IEC 42001 or SOC 2 Certification** | Engineering governance controls map to NIST AI RMF and ISO 42001 principles, but no accredited external audit has been performed. | Formal external management-system audit if required by enterprise clinic customers. |
| **Web-App Parity with Companion App Gates** | Review lifecycle and approval invalidation gates were implemented in the local companion workflow (`PR #17`, `PR #18`); parity on any browser-based review UI remains open. | Dedicated parity audit and automated tests for web-based clinical views. |
