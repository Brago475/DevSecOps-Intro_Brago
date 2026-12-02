# Lab 5 Summary: Assurance Claims

Owner: James Mardi
Branch: feature/lab5
Date: 2026-12-01

Each claim follows the five applied practices: claim, threat, control and evidence, positive and negative test, limitations and residual risk.

## Claim 1: Protected main branch

- Claim: No commit reaches main unless it arrives through a pull request whose required "test" check passes, and main cannot be force-pushed or deleted.
- Threat: T-02, Tampering, flow F2 (Developer to Repository), boundary TB-2.
- Control: Ruleset protect-main, id 28530077, active (ADR-015).
- Evidence: evidence/T-02/ (push logs, ruleset JSON, screenshots).
- Positive test: PR #1 with a passing check merged (commit 79bfc38).
- Negative test: N1 direct push rejected with GH013 "Changes must be made through a pull request". N2 force push rejected with GH013 "Cannot force-push to this branch". N3 PR #2 with a failing check could not merge. Each refusal names the rule, so each failed for the stated reason.
- Limitations: Solo variant with 0 required approvals, so the approval rule was not tested. N2 needed git reset --hard HEAD~1 first, or the push reports "Everything up-to-date".
- Residual risk: RR-03, one person can merge their own PR and signed commits are not required. Owner James Mardi, review 2026-12-15.

## Claim 2: Basket ownership

- Claim: A logged-in user can read only their own basket.
- Threat: T-01, Information disclosure, flow F1 (Internet user to App Service), boundary TB-1 to TB-4.
- Control: Central entitlement check that compares the caller to the object owner (ADR-011). Today only isAuthorized() and appendUserId() exist (server.ts line 386).
- Evidence: evidence/I-1/.
- Positive test: Alice (id 27) read her own basket 7 with 200. No token returned 401.
- Negative test: Alice's token on Bob's basket 8 returned 200 with {"status":"success","basket":8,"owner":28}. Expected 403. The control does not exist, so the claim is false.
- Limitations: Only the basket route was tested. Orders, cards and addresses were not.
- Residual risk: I-1 Open (violated). RR-01, routes missed when moving to central entitlement stay open. Owner James Mardi, review 2026-12-15.

## Claim 3: Admin surface not public

- Claim: Admin and operational endpoints are not reachable without an admin role.
- Threat: T-10 Elevation of privilege, T-13 and T-14 Information disclosure, flow F1, boundary TB-1 to TB-4.
- Control: Remove public /ftp, and add an admin role check on /metrics, /rest/admin/* and PUT /api/Products/:id (ADR-018).
- Evidence: evidence/lab5.6/extra-probes.tsv, evidence/lab5.3/juice-shop-metrics-banner.png, attack-surface.md.
- Positive test: None yet. The control is designed in ADR-018 but not built.
- Negative test: Unauthenticated GET on /ftp, /metrics, /rest/admin/application-version and /rest/admin/application-configuration all returned 200. Expected 401, 403 or 404. The isAuthorized() line for PUT /api/Products/:id is commented out (server.ts line 400).
- Limitations: /api-docs and /socket.io were not reviewed in depth. 15 routes that returned 500 or 400 with no token were not read in the code.
- Residual risk: I-5 Open (violated). RR-04 and RR-08. Owner James Mardi, review 2026-12-15.

## Status overview

| Status | Count | Items |
|--------|-------|-------|
| Validated | 1 | I-3 (T-02) |
| Open (violated) | 2 | I-1 (T-01), I-5 (T-10, T-13, T-14) |
| Open (untested) | 4 | I-2, I-4, I-6, I-7 |
| Residual risks | 8 | RR-01 to RR-08 (dispositions.md) |

## Threagile evidence gap (Lab 5.2)

| Risk removed in the model | YAML change | Live check still needed |
|---------------------------|-------------|--------------------------|
| unencrypted-communication | protocol https on the app links | TLS scan of the running endpoint |
| missing-authentication | authentication token on To App | Unauthenticated request must return 401 |
| unencrypted-asset | encryption transparent on app and storage | Storage encryption setting export |

The risk count fell from 23 to 18 only because the YAML changed. The 5.3 and 5.6 tests show the running app still has open routes.

## Limitations

- Lab 5.5 (Azure OIDC) was skipped, so I-2 and I-4 have no evidence (RR-02).
- Lab 5.7 used the solo variant approved by the instructor. Author and reviewer are the same person.
- Juice Shop ran locally on the lab server, not in Azure. Key Vault, the registry and App Service are designed but not deployed.
