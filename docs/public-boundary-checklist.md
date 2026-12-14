# Public-Boundary & Pre-Commit Sanitization Checklist

This repository is public and must remain strictly anonymized. Run every check in this document before committing or pushing changes. **If any check fails, stop and remediate before `git push` (fail-closed).**

---

## 1. Identity, Tenant, and Handle Check

- [ ] No real patient names, initials, chart numbers, MRNs, dates of birth, or clinical notes.
- [ ] No real clinic names, healthcare organization names, or geographic clinic addresses.
- [ ] No client, founder, partner, or reviewer personal names or email addresses.
- [ ] No private GitHub organization names, private repository owner handles, live links to private repositories, or unreplaced link placeholders (state the confidentiality boundary in plain prose, e.g., `Redacted private repo — PR #16, verification evidence available on request.`).
- [ ] No real identity-provider tenant domains (e.g., custom Auth0 tenants), Stripe account IDs, or production hostnames.

## 2. Local Environment & Workstation Path Check

- [ ] No absolute local workstation paths (macOS, Linux, or Windows user home directories).
- [ ] No local machine hostnames, internal IP addresses, or private VPN/Tailscale addresses.
- [ ] No screenshots, PDFs, CSVs, database dumps, or raw export artifacts staged in git.

## 3. Proprietary Source Code & Prompt Check

- [ ] No copied application source files, raw git diffs, or internal migrations/SQL DDL from private repositories.
- [ ] No proprietary LLM system prompts, few-shot clinical templates, or scoring rubrics.
- [ ] Code snippets (if any) are limited to generic, non-proprietary control patterns or verification commands.

## 4. Secrets, Keys, and Tokens Check

- [ ] No API keys, bearer tokens, JWTs, webhook signing secrets, or database connection strings.
- [ ] No `.env` files, `.pem`/`.key` certificates, or private configuration files staged (`git status --ignored` reviewed).

## 5. Claim-Boundary Integrity Check

- [ ] Technical controls verified in code/tests are clearly separated from unverified legal, operational, or vendor-contractual items.
- [ ] No claim of "PHIPA certified", "PIPEDA compliant", or "ISO 42001 certified" is made where only technical controls have been reviewed.
- [ ] All Mermaid diagrams render without syntax errors and contain no sensitive identifiers.

---

## 6. Automated Pre-Push Sanitization Scan

Run the following `ripgrep` (`rg`) commands from the root of `audit-case-studies/` before every `git push`. Every command should return **zero matches** (exit code `1`), except where a placeholder is explicitly documented.

### A. Workstation Paths, Emails, and Private URLs

```bash
rg -n --hidden --glob '!.git' \
  '(/(Users|home)/[A-Za-z0-9._-]+|[A-Za-z]:\\Users\\|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|github\.com/[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)' .
```

### B. Secrets, Tokens, Connection Strings, and Tenant Endpoints

```bash
rg -n --hidden --glob '!.git' --glob '!docs/public-boundary-checklist.md' -i \
  '(sk_live_|sk_test_|pk_live_|whsec_|ghp_|gho_|github_pat_|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|-----BEGIN [A-Z ]*PRIVATE KEY-----|postgres(ql)?://|mongodb(\+srv)?://|Bearer [A-Za-z0-9._-]{20,}|\.auth0\.com)' .
```

### C. Blocked File Types & Accidental Artifacts

```bash
find . -not -path '*/.git/*' \( \
  -name '.env*' -o -name '*.pem' -o -name '*.key' -o \
  -name '*.sqlite*' -o -name '*.db' -o -name '*.csv' -o -name '*.pdf' \
\)
```

### D. Optional: Client-Specific Denylist Check

Maintain a local-only denylist file **outside** this repository (never commit it) containing real client names, partner handles, clinic names, and internal domain fragments, then scan with:

```bash
rg -n --hidden --glob '!.git' -i -f /path/to/local-denylist.txt .
```

If any command above returns unexpected matches, scrub the affected files and re-run the entire scan before pushing.
