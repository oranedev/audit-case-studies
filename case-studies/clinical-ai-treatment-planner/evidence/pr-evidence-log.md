# Sanitized PR Evidence Log

This log records the sanitized engineering governance milestones verified during the `treatment-plans-generator` audit. All proprietary source code, internal file paths, raw diffs, and private repository owner identifiers have been omitted in accordance with the [Public-Boundary Policy](../../../README.md).

---

## PR #16 — Fail-Closed Security & Log Hygiene

- **Reference**: Redacted private repo — PR #16, verification evidence available on request.
- **Status**: Verified (Security & Privacy Remediation)
- **Frameworks Addressed**: Ontario PHIPA (Safeguards), PIPEDA (Safeguards), NIST AI RMF (`MANAGE 2.2`, `MANAGE 4.1`)

### Summary of Verified Controls
1. **Production Auth Guard (Fail-Closed)**:
   - Enforced strict startup/runtime authentication checks so production environments cannot start or serve clinical endpoints with bypassed or missing identity configuration.
2. **Fail-Closed Admin Key Verification**:
   - Hardened administrative endpoint protection to fail closed when admin credentials are unset or empty.
   - Replaced naive string equality with UTF-8 encoded constant-time comparison to mitigate timing side-channels.
3. **Configurable CORS Allowlist with Wildcard Rejection**:
   - Replaced permissive cross-origin defaults with an explicit configurable allowlist.
   - Added explicit rejection of wildcard (`*`) origin configurations in production deployments.
4. **Structured Log Hygiene & `LOG_LEVEL` Enforcement**:
   - Configured application logging to honor the environment's `LOG_LEVEL` setting rather than emitting hard-coded verbose output.
   - Stripped raw clinician identity attributes (`auth0_sub`, `email`) and clinical payload diagnostics from application log statements.
   - Hardened JSON parsing error handlers to log payload byte/character **length only**, preventing malformed clinical or user payloads from leaking into log aggregators.
5. **Automated Regression Tests**:
   - Added unit/integration regression tests validating fail-closed auth behavior, admin key rejection, CORS wildcard rejection, and absence of identity/clinical payload leakage in error logs.

### Verification Boundary
- Verified at the application code and automated test layer. Infrastructure-level logs (reverse proxy, container stdout routing) remain an operational configuration item tracked in the [Remediation Backlog](remediation-backlog.md).

---

## PR #17 — Read-Only Clinical Plan Review Window & Roadmap

- **Reference**: Redacted private repo — PR #17, verification evidence available on request.
- **Status**: Merged
- **Frameworks Addressed**: NIST AI RMF (`MAP 3.5`, `MANAGE 2.3`), ISO/IEC 42001 (Human Oversight & Transparency)

### Summary of Verified Controls
1. **Versioned Presentation Model**:
   - Decoupled the desktop review UI from raw LLM response structures via an explicit, versioned presentation schema, preventing silent UI breakage when upstream model formats evolve.
2. **Read-Only Local Desktop Review UI**:
   - Delivered a dedicated local review window inside the clinic companion app allowing clinicians to inspect structured AI-generated treatment plan drafts without modifying the underlying PMS database.
3. **Optional Local File Export**:
   - Added clinician-initiated local export of the reviewed plan for manual documentation workflows, keeping clinical artifacts inside the clinic's workstation boundary.
4. **Staged Delivery Gates**:
   - Established explicit architectural milestones separating read-only review (Phase 1) from lifecycle approval tracking (Phase 2) and any future PMS write-back (explicitly gated and deferred).

### Verification Boundary
- Local workstation handling of optional exported files (e.g., encrypted clinic shares vs. unmanaged downloads folders) requires clinic-side operational guidance.

---

## PR #18 — Local Clinician Review Lifecycle & Approval Gates

- **Reference**: Redacted private repo — PR #18, verification evidence available on request.
- **Status**: Merged
- **Frameworks Addressed**: Ontario PHIPA (Accuracy & Integrity), NIST AI RMF (`GOVERN 1.4`, `MANAGE 2.4`), ISO/IEC 42001 (AI Lifecycle Traceability)

### Summary of Verified Controls
1. **Practice & Database-Scoped Patient Locks**:
   - Bound active review sessions to an explicit practice identifier, local database identifier, and patient context lock to prevent cross-clinic or cross-patient draft mix-ups.
2. **Immutable AI Draft vs. Clinician-Edited Revision Tracking**:
   - Preserved the original AI-generated draft as an immutable record while storing clinician modifications as distinct tracked revisions, establishing clear provenance between machine-generated suggestions and clinician judgment.
3. **Automatic Approval Invalidation**:
   - Enforced state-machine transitions that automatically revoke prior approval whenever a clinician edits the draft or re-selects a patient context, requiring fresh explicit sign-off.
4. **Pre-Persistence Rejection of Failed Model Outputs**:
   - Blocked failed, incomplete, or schema-invalid LLM responses prior to local draft persistence so degraded AI outputs never enter the clinician review queue.
5. **PMS Write-Back Disabled by Default**:
   - Kept automated write-back to the local Practice Management System disabled by default, enforcing a conservative fail-safe posture until live PMS integration testing and clinical sign-off are complete.

### Verification Boundary
- Verified in the local companion application workflow. Equivalent lifecycle and approval-invalidation parity across any browser-based web UI remains an open item in the [Remediation Backlog](remediation-backlog.md).
