# ADR-018: Remove public /ftp and restrict /metrics and admin routes

- Status: Accepted, not implemented
- Date: 2026-12-01
- Owner: James Mardi
- Review date: 2026-12-15
- Threats: T-10, T-13, T-14
- Invariant: I-5

## Context

The attack surface work found routes that answer with no token:

- /ftp returned 200 and lists files
- /metrics returned 200 and shows runtime and business data
- /rest/admin/application-version and /rest/admin/application-configuration returned 200
- PUT /api/Products/:id has its `isAuthorized()` line commented out (server.ts line 400)

Evidence: `evidence/lab5.6/extra-probes.tsv`, `evidence/lab5.3/juice-shop-metrics-banner.png`, `attack-surface.md` class 2.

## Decision

Reduce the surface instead of defending each route:

- Remove the public /ftp route. Files that customers need are served from a fixed list.
- Put an admin role check in front of /metrics and /rest/admin/*. Metrics are collected over the internal network only.
- Restore a role check on PUT /api/Products/:id.
- New routes are denied by default until they are added to the route table with a class.

## Consequences

- Fewer public entry points to test and monitor.
- The monitoring system needs its own credential or internal access to read /metrics.
- The front end must stop calling /rest/admin/application-configuration without a token, or that endpoint must be split into a public part and an admin part.

## Validation

- Negative test: unauthenticated GET on /ftp, /metrics and both /rest/admin routes must return 401, 403 or 404. Today all four return 200.
- Negative test: unauthenticated PUT /api/Products/1 must return 401.
- Positive test: an admin token on /metrics returns 200.

## Residual risk

RR-04: /api-docs (301) and /socket.io (400) are still public and were not reviewed in depth. Owner James Mardi, review 2026-12-15.
