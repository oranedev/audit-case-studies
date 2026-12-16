# Audit Case Studies

Public, strictly anonymized technical privacy, security, and AI governance audit case studies.

Each case study in this repository documents real architectural reviews, threat-boundary analyses, and engineering remediation milestones performed on private systems—published **without** exposing proprietary source code, client or partner identities, credentials, internal endpoints, or Personal Health Information (PHI) / Personally Identifiable Information (PII).

## Case Study Index

| Case Study | Domain | Clinic / Business Value | Frameworks & Regulations | Status | Entry Point |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Clinical AI Treatment Planner** | Healthcare / Dental AI (Multi-LLM + Local PMS Companion) | Keeps direct patient identity inside the clinic, blocks leaked logs and open production auth, keeps dentists in control of every draft, and maps the exact legal and technical steps left before live rollout. | Ontario PHIPA, Federal PIPEDA, NIST AI RMF, ISO/IEC 42001 | Active Audit (Remediation In Progress) | [case-studies/clinical-ai-treatment-planner/](case-studies/clinical-ai-treatment-planner/README.md) |

## Public-Boundary & Anonymization Policy (Fail-Closed)

This repository operates under a **fail-closed public-boundary policy**. Any artifact that cannot be verified as free of private identifiers, proprietary implementation details, or sensitive data is excluded from publication.

1. **Zero Private Source Code**: No proprietary application code, system prompts, internal database schemas, or raw git diffs are copied or vendored. Only high-level architectural abstractions, sanitized control patterns, and redacted change summaries are published.
2. **Zero PHI / PII / Client Identifiers**: No real patient names, chart/MRN numbers, dates of birth, clinic names, founder or partner names, private repository owner handles, email addresses, or workstation file paths appear anywhere in this repository.
3. **Zero Secrets or Live Endpoints**: No `.env` files, API keys, webhook secrets, identity-provider tenant domains, database connection strings, or private internal URLs are committed.
4. **Honest Claim Boundaries**: Every case study explicitly separates **verified technical controls** (evidenced by code review and automated tests) from **uncertified, legal, or open items** (e.g., formal legal de-identification opinions, production validation, or executed vendor DPAs/BAAs).
5. **Redacted PR References**: Private repository pull requests are referenced by numeric ID only (e.g., `PR #16`), with proprietary links withheld under confidentiality and sanitized verification summaries provided in the evidence log. (*"Link withheld under client confidentiality; architectural patterns, test coverage, and claim boundaries are documented in the sanitized summary."*)

## Pre-Commit Governance

Before adding or updating any file in this repository, contributors must complete the deterministic sanitization gate in [docs/public-boundary-checklist.md](docs/public-boundary-checklist.md).

## Repository Structure

```text
audit-case-studies/
├── .gitignore
├── README.md
├── docs/
│   └── public-boundary-checklist.md
└── case-studies/
    └── clinical-ai-treatment-planner/
        ├── README.md
        ├── docs/
        │   ├── data-flow-anonymization-map.md
        │   ├── five-question-seam-spec.md
        │   └── claim-boundaries.md
        └── evidence/
            ├── pr-evidence-log.md
            └── remediation-backlog.md
```
