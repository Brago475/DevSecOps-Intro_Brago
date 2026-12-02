# Lab 5 Summary: Architecture Assurance Review

Owner: James Mardi
Branch: feature/lab5
Date: 2026-12-01

## Files

| File | Lab part |
|------|----------|
| `threat-model.json`, `architecture-v2.png`, `architecture-v2.md` | 5.1 DFD and threat model |
| `../../labs/lab2/threagile-model-secure.yaml` | 5.2 Threagile secure model |
| `threat-register.md` | 5.1 and 5.2 threats, Threagile results |
| `attack-surface.md` | 5.3 entry points, 5.6 choke point audit |
| `evidence/T-02/`, `adr/ADR-015-protect-main-ruleset.md` | 5.4 rulesets |
| `invariants.md` | 5.6 invariants |
| `adr/` (ADR-011, 014, 015, 018) | Decisions |
| `peer-review-received.md`, `dispositions.md` | 5.7 review |

## Claim blocks

Each claim lists what was claimed, how it was checked, and what the evidence shows.

### 1. Threat modeling (5.1)

- Claim: the reference system has 9 elements, 9 flows and 6 trust boundaries, with 17 threats that cover all 6 STRIDE categories.
- Method: Threat Dragon 2.6.2 model, threats attached to the flow or element they affect.
- Evidence: `threat-model.json` (17 threats), `threat-register.md` (STRIDE coverage line).
- Result: Supported. 4 threats (T-13 to T-16) were found only after the 5.3 attack surface work, so the first DFD was incomplete.

### 2. Threat modeling as code (5.2)

- Claim: the secure Threagile model lowers the risk count from 23 to 18.
- Method: ran Threagile 0.9.1 on the baseline and secure YAML and compared the outputs.
- Evidence: `evidence/lab5.2-threagile-compare.txt`.
- Result: Partly supported. The 5 removed risks (3 rule types) went away only because the YAML changed. Nothing in the running system was changed or tested. See the evidence gap below.

### 3. Attack surface (5.3)

- Claim: the app exposes 24 public, 12 authenticated, 3 admin-named and 15 unclear entry points.
- Method: 4 sources (ZAP baseline, front-end JS bundle, unauthenticated probing, DevTools HAR).
- Evidence: `evidence/lab5.3/`, `evidence/lab5.6/extra-probes.tsv`, `attack-surface.md`.
- Result: Supported. /ftp, /metrics and 2 /rest/admin routes return 200 with no token.

### 4. Protected main branch (5.4, T-02, I-3)

- Claim: no change reaches main without a pull request and a passing "test" check.
- Method: 1 positive test and 3 negative tests against ruleset protect-main (id 28530077).
- Evidence: `evidence/T-02/` (N1 and N2 rejected with GH013, N3 blocked on PR #2, PR #1 merged).
- Result: **Validated.**

### 5. Object ownership (5.6, T-01, I-1)

- Claim: a user can only read their own basket.
- Method: Alice (id 27) requested Bob's basket 8 (owner 28) with her own valid token.
- Evidence: `evidence/I-1/negative-bob-basket.json` returned `{"status":"success","basket":8,"owner":28}`.
- Result: **Violated.** The route has `isAuthorized()` and `appendUserId()` (server.ts line 386), but neither compares owners. Fix: ADR-011.

## Status overview

| Status | Count | Items |
|--------|-------|-------|
| Validated | 1 | I-3 (T-02) |
| Violated | 2 | I-1 (T-01), I-5 (T-10, T-13, T-14) |
| Untested | 4 | I-2, I-4, I-6, I-7 |
| Residual risks | 8 | RR-01 to RR-08 (`dispositions.md`) |

## Threagile evidence gap

| Risk removed in the model | YAML change | Live check still needed |
|---------------------------|-------------|--------------------------|
| unencrypted-communication | protocol https on the app links | TLS scan of the running endpoint |
| missing-authentication | authentication token on To App | Unauthenticated request must return 401 |
| unencrypted-asset | encryption transparent on app and storage | Storage encryption setting export |

A model only shows what the YAML says. The 5.3 and 5.6 tests show the running app still has open routes, so a lower Threagile count is not proof of a safer system.

## Limitations

- Lab 5.5 (Azure OIDC) was skipped, so I-2 and I-4 have no evidence (RR-02).
- The review in 5.7 used the solo variant, approved by the instructor. Author and reviewer are the same person.
- The N2 force push test ran `git reset --hard HEAD~1` before the push. Without it the push reports "Everything up-to-date" and tests nothing.
- Juice Shop ran locally on the lab server, not in Azure. Azure parts of the model (Key Vault, registry, App Service) are designed but not deployed.
- The 15 routes that return 500 or 400 with no token were not read in the code (RR-08).
