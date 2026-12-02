# Dispositions (Unit 05)

Owner: James Mardi
Date: 2026-12-01
Review: `peer-review-received.md` (solo variant, approved by the instructor, Dr. Melie)

Dispositions:

- Accepted: the finding is correct and was fixed. The fix is named.
- Rejected: the work stays as it is. The reason cites an ADR or evidence.
- Deferred: the finding is correct but out of scope for this lab. It becomes a residual risk (RR) with an owner and a review date.

| ID | Disposition | Action or reason | Link |
|----|-------------|------------------|------|
| R-01 | Accepted | Class 4 renamed "Owner ID passed", and a note added that it is not proof of entitlement. The basket row now shows both checks at line 386 and the 200 result. | attack-surface.md (commit e0fab96), ADR-011 |
| R-02 | Accepted | Added PUT /api/Products/:id as entry point 22 and class 2 row 13. Added to I-5 and to the ADR-018 decision. | attack-surface.md, invariants.md, ADR-018 |
| R-03 | Accepted | Added the evidence gap table. Each removed risk lists the live test still needed. | threat-register.md (Threagile section) |
| R-04 | Deferred | Needs an Azure subscription with OIDC set up, which Lab 5.5 covers and which was skipped. | RR-02 |
| R-05 | Rejected | This is a solo repository. One required approval would block every merge, because the author cannot approve their own PR. The rules that do matter were tested: N1 and N2 rejected, N3 blocked. The gap is still recorded. | ADR-015, `evidence/T-02/`, RR-03 |
| R-06 | Rejected | Without the reset, the push says "Everything up-to-date" and nothing is tested. After the reset, the push really tries to rewrite main, and GitHub rejected it with GH013 "Cannot force-push to this branch". The change is listed as a limitation in the summary. | `evidence/T-02/N2-force-push.txt` |
| R-07 | Deferred | Needs a deployed Key Vault and a payment provider sandbox. | RR-05, RR-06 |
| R-08 | Deferred | A WAF is a design decision with cost, and it needs its own ADR. | RR-07 |
| R-09 | Deferred | Each of the 15 handlers must be read in the code. The list is kept for the next review. | RR-08, `evidence/lab5.3/unauth-status.tsv` |

## Residual risk register

| RR | Risk | Source | Owner | Review |
|----|------|--------|-------|--------|
| RR-01 | Routes missed during the move to central entitlement stay open | ADR-011 | James Mardi | 2026-12-15 |
| RR-02 | Pipeline identity and digest deploy are untested (I-2, I-4) | ADR-014, R-04 | James Mardi | 2026-12-15 |
| RR-03 | One person can merge their own PR, and signed commits are not required | ADR-015, R-05 | James Mardi | 2026-12-15 |
| RR-04 | /api-docs and /socket.io are public and not reviewed in depth | ADR-018 | James Mardi | 2026-12-15 |
| RR-05 | Key Vault reads are not proven logged (I-6) | R-07 | James Mardi | 2026-12-15 |
| RR-06 | Payment webhook signature is not verified (I-7) | R-07 | James Mardi | 2026-12-15 |
| RR-07 | No WAF decision (Threagile missing-waf) | R-08 | James Mardi | 2026-12-15 |
| RR-08 | 15 routes that return 500 or 400 with no token are not reviewed | R-09 | James Mardi | 2026-12-15 |

## Approval

All High findings are Accepted and fixed. No finding is left without a disposition.
