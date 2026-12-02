# ADR-015: Protect main with a repository ruleset

- Status: Accepted, validated
- Date: 2026-12-01
- Owner: James Mardi
- Review date: 2026-12-15
- Threats: T-02, T-17
- Invariant: I-3

## Context

Anyone with write access could push directly to main or force push over its history. That skips review and CI, and the pipeline then deploys whatever is on main (T-02).

## Decision

Apply a branch ruleset named protect-main (id 28530077, enforcement active) to main with these rules:

- Block branch deletion
- Block force pushes (non fast forward)
- Require a pull request before merging
- Require the status check "test" to pass

## Consequences

- Every change to main is a pull request with a passing check.
- If GitHub Actions is down, the check never reports and merges are blocked. This fails closed.
- Required approvals are set to 0, because this is a solo repository.

## Validation

Tested in Brago475/cps5981-lab5-rulesets:

| Test | Action | Result | Evidence |
|------|--------|--------|----------|
| P | PR #1 with a passing check | Merged (commit 79bfc38) | `T-02-P-positive-pr.png`, `P-positive-push.txt` |
| N1 | Direct push to main | Rejected, GH013 "Changes must be made through a pull request" | `N1-direct-push.txt` |
| N2 | Force push rewriting main | Rejected, GH013 "Cannot force-push to this branch" | `N2-force-push.txt` |
| N3 | PR #2 with a failing check | Merge blocked, PR left open | `N3-push.txt`, `T-02-N3-blocked-pr.png` |

Ruleset export: `T-02-effective-rules.json`, `T-02-rulesets.json`. All files are in `evidence/T-02/`.

## Residual risk

RR-03: with 0 required approvals, one person can open and merge their own PR, and signed commits are not required (T-17). Add a reviewer and a signed commit rule when a second maintainer joins. Owner James Mardi, review 2026-12-15.
