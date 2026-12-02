# Review Received (Unit 05)

- Variant: solo. The solo variant was approved by the instructor, Dr. Melie.
- Reviewer: James Mardi (self-review)
- Author: James Mardi
- Date: 2026-12-01
- Method: each artifact was reviewed against the Lab 5 checklist after it was committed, by re-reading it and re-checking every claim against the evidence files and the Juice Shop source (server.ts, commit bbcf269).

## Limitation of a solo review

The author and the reviewer are the same person, so a solo review can miss the same blind spots twice. To reduce this, every finding below had to point at a file, a line number or a test result, not an opinion.

## Findings

| ID | Artifact | Finding | Severity |
|----|----------|---------|----------|
| R-01 | attack-surface.md | The first draft put routes with `appendUserId()` in an "entitlement" class. The basket route also has `appendUserId()` (server.ts line 386) and still leaked Bob's basket, so that class name claims a control that does not exist. | High |
| R-02 | attack-surface.md, invariants.md | PUT /api/Products/:id was missing from the surface. Its `isAuthorized()` line is commented out (server.ts line 400), so it is open with no token. | High |
| R-03 | threat-register.md | The Threagile secure model removed 3 risks only by changing YAML. Those risks must not be shown as mitigated. | Medium |
| R-04 | invariants.md, ADR-014 | I-2 and I-4 have no evidence because Lab 5.5 (Azure OIDC) was skipped. | Medium |
| R-05 | ADR-015 | The ruleset requires 0 approvals, so one person can open and merge their own pull request. Asks for 1 required approval. | Medium |
| R-06 | evidence/T-02 | The N2 force push test used `git reset --hard HEAD~1` before the push, which is not the exact step in the lab text. Asks whether N2 is still a valid test. | Low |
| R-07 | invariants.md | I-6 (Key Vault access) and I-7 (payment confirmation) have no ADR. | Medium |
| R-08 | threat-register.md | Threagile rule missing-waf still fires and has no decision. | Low |
| R-09 | attack-surface.md | 15 routes returned 500 or 400 with no token and were not read in the code. | Medium |
