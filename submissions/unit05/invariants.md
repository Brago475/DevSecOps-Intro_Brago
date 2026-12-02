# Security Invariants (Unit 05)

Owner: James Mardi
Next review: 2026-12-15

An invariant is a rule that must always be true. Each one lists the mechanism that enforces it, what the system does when that mechanism is unavailable, and a negative test that tries to break it.

## Summary

| ID | Invariant | ADR | Threats | Status |
|----|-----------|-----|---------|--------|
| I-1 | A user can only read or change objects they own | ADR-011 | T-01, T-08, T-15 | Open (violated) |
| I-2 | Only the pipeline identity, from main of this repo, can push images and deploy | ADR-014 | T-03, T-07 | Untested |
| I-3 | Every change to main goes through a PR with a passing required check | ADR-015 | T-02, T-17 | Validated |
| I-4 | Production runs only images pinned by digest that the pipeline built | ADR-014 | T-04 | Untested |
| I-5 | Admin and operational endpoints are not reachable without an admin role | ADR-018 | T-10, T-13, T-14 | Open (violated) |
| I-6 | Secrets are read only from Key Vault by the app identity, and every read is logged | None yet (RR) | T-05, T-06 | Untested |
| I-7 | An order is marked paid only after a signed, server-side payment confirmation | None yet (RR) | T-11, T-12 | Untested |

## I-1: Object ownership

- Rule: a request that names an object ID (basket, order, card, address) succeeds only if the caller owns that object or has an admin role.
- Mechanism: one central entitlement middleware in App Service that compares the token's user ID to the object's owner before the handler runs (ADR-011). Today only `isAuthorized()` and `appendUserId()` exist, and neither compares owners.
- When unavailable: fail closed. If the owner lookup fails, return 403 or 503, never the object.
- Negative test: log in as Alice (id 27) and request Bob's basket 8 (owner 28). Expected 403.
- Result: Open (violated). The request returned 200 with `{"status":"success","basket":8,"owner":28}`.
- Evidence: `evidence/I-1/negative-bob-basket.json`, `positive.txt` (own basket 7 returned 200), `no-token.txt` (401 with no token), `who-is-who.json`.

## I-2: Pipeline identity

- Rule: only a workflow run from the main branch of Brago475/DevSecOps-Intro_Brago can get an Azure token that pushes images or deploys.
- Mechanism: OIDC federated credential bound to the repo and branch subject, with a role scoped to one resource group (ADR-014). No long-lived secrets in GitHub.
- When unavailable: deploy fails. There is no fallback to a stored password or key.
- Negative test: run the same workflow from a feature branch and request a token. Expected: Azure rejects the subject.
- Result: Untested. Lab 5.5 (Azure OIDC) was skipped.
- Evidence: None.

## I-3: Protected main branch

- Rule: no commit reaches main except through a pull request whose required "test" check passed.
- Mechanism: GitHub ruleset protect-main (id 28530077, active) with deletion block, no force push, pull request required, required status check "test" (ADR-015).
- When unavailable: if GitHub Actions is down, the required check never reports, so merges are blocked. The rule fails closed.
- Negative tests:
  - N1 direct push to main: rejected with GH013 "Changes must be made through a pull request"
  - N2 force push rewriting main: rejected with GH013 "Cannot force-push to this branch"
  - N3 PR with a failing check: merge blocked (PR #2 left open)
- Positive test: PR #1 with a passing check merged (commit 79bfc38).
- Result: Validated.
- Evidence: `evidence/T-02/` (push logs, ruleset JSON, screenshots).

## I-4: Image integrity

- Rule: App Service runs an image only by its sha256 digest, and only a digest the pipeline produced.
- Mechanism: the deploy step passes the digest from the build output, never a tag (ADR-014).
- When unavailable: if the digest is missing, the deploy step fails instead of falling back to `latest`.
- Negative test: retag a different image as the deployed tag in the registry, restart the app, and confirm the running digest did not change.
- Result: Untested.
- Evidence: None.

## I-5: Admin surface not public

- Rule: /ftp, /metrics and /rest/admin/* return 401, 403 or 404 to any caller without an admin role. Write routes such as PUT /api/Products/:id require a role.
- Mechanism: remove /ftp, and put an admin role check in front of /metrics, /rest/admin/* and product writes (ADR-018).
- When unavailable: deny by default.
- Negative test: unauthenticated GET on each route.
- Result: Open (violated). /ftp, /metrics, /rest/admin/application-version and /rest/admin/application-configuration all returned 200 with no token. The check on PUT /api/Products/:id is commented out (server.ts line 400).
- Evidence: `evidence/lab5.6/extra-probes.tsv`, `evidence/lab5.3/juice-shop-metrics-banner.png`.

## I-6: Secret access

- Rule: application secrets live only in Key Vault, are read only by the App Service managed identity, and each read is logged.
- Mechanism: Key Vault references in app settings, access policy for the managed identity only, diagnostic logs sent to a log workspace.
- When unavailable: the app fails to start rather than using a secret stored in plain app settings.
- Negative test: read a secret with a different identity (expected denied), then read with the app identity and find the log entry.
- Result: Untested. No ADR yet, recorded as residual risk.
- Evidence: None.

## I-7: Payment confirmation

- Rule: an order is marked paid only after the payment provider confirms it through a signed webhook, checked on the server.
- Mechanism: verify the webhook signature and compare the paid amount with the stored order total.
- When unavailable: the order stays pending. It is never marked paid from browser data.
- Negative test: send an unsigned webhook, and send a webhook with a changed amount. Both are expected to be rejected.
- Result: Untested. No ADR yet, recorded as residual risk.
- Evidence: None.