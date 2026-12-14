# Data Flow & Anonymization Map

This document maps how clinical and account data moves across trust boundaries in the audited `treatment-plans-generator` architecture, documenting where Personal Health Information (PHI) remains local, where anonymization/minimization is applied, and what technical controls enforce each transition.

## 1. End-to-End Trust-Boundary Diagram

```mermaid
flowchart LR
    subgraph Z1["Zone 1: Clinic Local Network (HIC Boundary)"]
        PMS["Local Dental PMS Database\n(Full PHI: Name, DOB, Chart/MRN, Clinical Notes)"]
        COMP["Local Companion App\n(Identity Stripper & Schema Filter)"]
        UI["Local Clinician Review UI\n(Immutable AI Draft vs. Clinician Edit,\nApproval Gate & Write-Back Disabled)"]
    end

    subgraph Z2["Zone 2: Cloud Application Boundary (FastAPI)"]
        AUTH["Auth0 IdP\n(Clinician JWT / RBAC)"]
        API["FastAPI Backend\n(Fail-Closed Auth, Admin Guard,\nStrict CORS, Log Hygiene)"]
        DB["PostgreSQL\n(Sanitized Plan State &\nAccount Metadata)"]
        BILL["Stripe\n(Clinic Subscription Billing)"]
    end

    subgraph Z3["Zone 3: External AI Inference Boundary"]
        LLM["Hosted Multi-LLM Providers\n(De-Identified Clinical Context Only)"]
    end

    PMS -->|"Read-only local query (Practice/DB-scoped lock)"| COMP
    COMP -->|"TLS: Stripped clinical payload (No Name, DOB, MRN)"| API
    AUTH -->|"JWT verification (Fail-closed in prod)"| API
    API <-->|"Sanitized records (No raw PHI/PII logs)"| DB
    API <-->|"Subscription status (No clinical data)"| BILL
    API -->|"De-identified prompt (Schema-validated)"| LLM
    LLM -->|"Structured JSON draft (Fail-closed validation)"| API
    API -->|"Validated draft response"| COMP
    COMP -->|"Reject failed outputs before local draft persistence"| UI
    UI -.->|"PMS write-back DISABLED BY DEFAULT"| PMS
```

## 2. Stage-by-Stage Control Matrix

| Stage | Trust Boundary | Data Crossing Boundary | Technical Controls Implemented | Open Gaps / Claim Limits |
| :--- | :--- | :--- | :--- | :--- |
| **1. Local Clinical Intake** | Zone 1 (Clinic LAN: PMS to Companion App) | Full patient record in local memory (chart/MRN, demographics, clinical findings, radiographs/notes metadata). | Practice and database-scoped patient context locks (`PR #18`); read-only PMS extraction; no raw PMS credentials synced to cloud. | Live production PMS schema variations not yet validated across multiple clinic environments. |
| **2. Workstation-Local Stripping** | Zone 1 Egress Gate (Companion App to Cloud API) | Direct identifiers removed locally; only structured clinical findings and anonymized treatment context cross TLS. | Workstation-local identity stripping prior to HTTP egress; explicit allowlist of clinical payload fields. | Free-text clinical notes may still carry indirect identifiers; formal legal/statistical re-identification risk assessment not yet completed. |
| **3. Cloud API Ingress & Auth** | Zone 2 (FastAPI Backend, Auth0, Stripe) | Authenticated clinician JWT, clinic account metadata, and stripped clinical request payload. | Production fail-closed auth guard; fail-closed admin key check with UTF-8 constant-time comparison; strict CORS allowlist rejecting wildcards; `LOG_LEVEL` enforcement; raw `auth0_sub`, `email`, and clinical payloads stripped from logs; length-only JSON error logging (`PR #16`). | Web-app frontend parity with companion-app stripping and review gates requires verification; automated DB retention/TTL purge job not yet scheduled. |
| **4. Hosted Multi-LLM Inference** | Zone 2 to Zone 3 (FastAPI to External LLM APIs) | Stripped clinical context and structured output schema instructions; returns structured treatment-plan draft. | Multi-LLM routing with strict response schema validation; malformed or failed model outputs rejected before persistence (`PR #18`). | Executed vendor DPAs/BAAs and verified zero-data-retention (ZDR) enterprise agreements remain open governance prerequisites. |
| **5. Local Clinician Review & Approval** | Zone 1 Return Path (Companion App UI) | Versioned presentation model of AI draft re-associated locally with locked patient context for clinician review. | Read-only review window and optional local file export (`PR #17`); immutable AI draft preserved separately from clinician-edited revisions; automatic approval invalidation on any edit or patient re-selection; PMS write-back disabled by default (`PR #18`). | End-to-end clinical human-factors testing and formal policy for optional exported files (local workstation hygiene) remain open. |

## 3. Architectural Invariants

1. **No Direct PHI in Cloud Persistence or Logs**: Direct patient identifiers (name, DOB, chart/MRN, contact details) are designed to remain exclusively inside Zone 1 (the Health Information Custodian's local clinic network).
2. **Fail-Closed Validation at Every Seam**: Missing production auth configuration, malformed admin credentials, wildcard CORS origins, or failed LLM outputs reject execution rather than degrading silently.
3. **Human-in-the-Loop (HITL) Separation**: AI-generated drafts are immutable baseline artifacts; any clinician modification creates a distinct revision and invalidates prior approval state until explicitly re-approved.
