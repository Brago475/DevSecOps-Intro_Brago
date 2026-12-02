# Threat Register: CPS5981 Reference System (Unit 05)

Owner: James Mardi
Model: `threat-model.json` (Threat Dragon 2.6.2), diagram `architecture-v2.png`
Next review: 2026-12-15

## Trust boundaries

| ID | Boundary |
|----|----------|
| TB-1 | Internet (untrusted users and browsers) |
| TB-2 | GitHub organization and pipeline |
| TB-3 | Azure subscription |
| TB-3a | Artifact (container) registry |
| TB-4 | App VNet (App Service, Azure SQL) |
| EXT | External payment API (out of scope) |

## Status meanings

| Status | Meaning |
|--------|---------|
| Open | Mitigation is designed (ADR) but not tested |
| Validated | Positive and negative tests passed, evidence committed |
| Open (violated) | A negative test showed the control does not hold; the fix is in an ADR but not built yet |

## Threats

| ID | STRIDE | Element/flow | Boundary | Threat | Mitigation (ADR) | Validation method | Evidence | Status/owner |
|----|--------|--------------|----------|--------|------------------|-------------------|----------|--------------|
| T-01 | I | F1 HTTPS request | TB-1 to TB-4 | Basket IDOR: any logged-in user can read another user's basket by changing the ID | Central entitlement check (ADR-011) | Negative test: Alice token reads Bob basket 8 | `evidence/I-1/` | Open (violated) / James Mardi, 2026-12-15 |
| T-02 | T | F2 git push SSH | TB-2 | Direct or force push to main skips review and CI | Ruleset protect-main (ADR-015) | 1 positive PR, 3 negative tests (direct, force, failing check) | `evidence/T-02/` | Validated / James Mardi, 2026-12-15 |
| T-03 | S | F3 OIDC + HTTPS push | TB-2 to TB-3a | Another repo or branch requests a token as the deploy identity | OIDC subject bound to repo and branch (ADR-014) | Token request from an unlisted branch must fail | None (5.5 skipped) | Open / James Mardi, 2026-12-15 |
| T-04 | T | F4 pull by digest | TB-3a to TB-4 | Tag is moved to a tampered image | Deploy by digest only (ADR-014) | Retag image, confirm App Service still runs old digest | None | Open / James Mardi, 2026-12-15 |
| T-05 | R | Key Vault | TB-3 | Secret reads cannot be traced to an identity | Key Vault diagnostic logs to workspace | Read a secret, find the log entry | None | Open / James Mardi, 2026-12-15 |
| T-06 | I | F5a secret read | TB-4 to TB-3 | Secrets leak through app settings or logs | Managed identity, Key Vault references only | Search app settings and logs for secret values | None | Open / James Mardi, 2026-12-15 |
| T-07 | E | F3 OIDC + HTTPS push | TB-2 to TB-3a | Pipeline identity has more rights than push and deploy | Scoped role on one resource group (ADR-014) | Pipeline identity tries to create a resource outside scope | None | Open / James Mardi, 2026-12-15 |
| T-08 | D | App Service | TB-4 | Auth middleware fails open or is overloaded | Fail closed in ADR-011 | Stop the auth dependency, expect 401/503 not 200 | None | Open / James Mardi, 2026-12-15 |
| T-09 | E | F5b SQL query (TDS over TLS) | TB-4 | App DB login can change schema or read all tables | Least privilege DB user | App user tries DDL, expect denied | None | Open / James Mardi, 2026-12-15 |
| T-10 | E | F1 HTTPS request | TB-1 to TB-4 | Admin routes reachable from the internet | Restrict admin routes (ADR-018) | Unauthenticated and customer requests to admin routes | `evidence/lab5.6/extra-probes.tsv` | Open / James Mardi, 2026-12-15 |
| T-11 | S | F6b webhook | EXT to TB-4 | Forged payment webhook marks an order paid | Verify webhook signature | Send unsigned webhook, expect reject | None | Open / James Mardi, 2026-12-15 |
| T-12 | T | F6 payment call | TB-4 to EXT | App trusts payment result sent from the browser | Confirm payment server side | Change amount in request, expect mismatch reject | None | Open / James Mardi, 2026-12-15 |
| T-13 | I | F1 HTTPS request | TB-1 to TB-4 | /ftp lists and serves internal files without login | Remove public /ftp (ADR-018) | Unauthenticated GET /ftp | `evidence/lab5.6/extra-probes.tsv` | Open / James Mardi, 2026-12-15 |
| T-14 | I | F1 HTTPS request | TB-1 to TB-4 | /metrics exposes runtime and business data | Restrict /metrics (ADR-018) | Unauthenticated GET /metrics | `evidence/lab5.3/juice-shop-metrics-banner.png` | Open / James Mardi, 2026-12-15 |
| T-15 | I | F1 HTTPS request | TB-1 to TB-4 | Order tracking and stock endpoints answer without entitlement | Central entitlement check (ADR-011) | Request another user's order ID | `evidence/lab5.6/extra-probes.tsv` | Open / James Mardi, 2026-12-15 |
| T-16 | S | F1 HTTPS request | TB-1 to TB-4 | Open redirect used for phishing links | Redirect allowlist | Redirect to an outside domain, expect reject | None | Open / James Mardi, 2026-12-15 |
| T-17 | R | F2 git push SSH | TB-2 | Unsigned commits cannot be tied to a person | Require signed commits (extend ADR-015) | Push an unsigned commit through a PR, expect block | None | Open / James Mardi, 2026-12-15 |

## STRIDE coverage

S: T-03, T-11, T-16. T: T-02, T-04, T-12. R: T-05, T-17. I: T-01, T-06, T-13, T-14, T-15. D: T-08. E: T-07, T-09, T-10.
Every STRIDE category has at least one threat.

## Entry points missed by DFD v1

The attack surface work in 5.3 found entry points the first DFD did not show. They were added as threats on F1:

- T-13: /ftp file listing
- T-14: /metrics endpoint
- T-15: order tracking and product stock endpoints
- T-16: redirect endpoint

## Threagile results (Lab 5.2)

| Model | Critical | High | Elevated | Medium | Low | Total |
|-------|----------|------|----------|--------|-----|-------|
| Baseline | 0 | 0 | 4 | 14 | 5 | 23 |
| Secure | 0 | 0 | 1 | 12 | 5 | 18 |

Source: `evidence/lab5.2-threagile-compare.txt`

### Top 5 baseline risks mapped to STRIDE

| Threagile rule | STRIDE | Register link |
|----------------|--------|---------------|
| missing-authentication | S | T-01, T-10 |
| cross-site-scripting | T | Not in register yet (code property) |
| unencrypted-communication (user browser) | I | F1 |
| unencrypted-communication (reverse proxy) | I | F1 |
| missing-vault | I | T-06 |

### Evidence gap

These risks went away only because the YAML changed. The running system was not changed or tested.

| Risk removed | YAML change | Evidence still needed |
|--------------|-------------|-----------------------|
| unencrypted-communication | protocol https on both links | TLS scan of the live endpoint |
| missing-authentication | authentication token on To App | Unauthenticated request returns 401 |
| unencrypted-asset | encryption transparent on app and storage | Storage encryption setting export |

### Rules still firing

- cross-site-scripting: a code property. No YAML change can close it; it needs output encoding and a scan.
- missing-waf: needs a design decision and an ADR before it can be closed or accepted as residual risk.