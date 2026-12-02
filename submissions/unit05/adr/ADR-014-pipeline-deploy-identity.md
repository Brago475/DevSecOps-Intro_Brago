# ADR-014: Pipeline deploy identity (OIDC) and deploy by digest

- Status: Accepted, not tested
- Date: 2026-12-01
- Owner: James Mardi
- Review date: 2026-12-15
- Threats: T-03, T-04, T-07
- Invariants: I-2, I-4

## Context

The GitHub Actions workflow builds an image, pushes it to the container registry (TB-3a) and deploys it to App Service (TB-4). If the workflow uses a stored secret, anyone who gets that secret can deploy. If it deploys by tag, anyone who can move the tag can change what runs in production.

## Decision

- The workflow gets Azure access only through OIDC federation. The federated credential is bound to this repository and the main branch. No long-lived client secret is stored in GitHub.
- The pipeline identity has one role, scoped to the single resource group that holds the registry and App Service.
- The deploy step uses the image digest (sha256) from the build output, never a tag.

## Consequences

- There is no deploy secret to leak or rotate.
- Feature branches cannot deploy. Testing a deploy from a branch needs a separate, explicit credential.
- Rollback must use an older digest, not a tag name.

## Validation

- Negative test (I-2): request a token from a feature branch run. Expected: rejected by Azure.
- Negative test (I-2, T-07): the pipeline identity tries to create a resource outside its resource group. Expected: denied.
- Negative test (I-4): retag a different image, restart the app, confirm the running digest did not change.
- None of these were run. Lab 5.5 (Azure OIDC) was skipped.

## Residual risk

RR-02: the OIDC binding and role scope are designed but untested, so I-2 and I-4 have no evidence. Owner James Mardi, review 2026-12-15.
