# ADR-011: Central entitlement check for object access

- Status: Accepted, not implemented
- Date: 2026-12-01
- Owner: James Mardi
- Review date: 2026-12-15
- Threats: T-01, T-08, T-15
- Invariant: I-1

## Context

Juice Shop has a central identity check (`security.isAuthorized()`, 24 uses) and a helper that passes the caller's ID along (`security.appendUserId()`, 18 uses). Neither one compares the caller to the owner of the object being requested. The basket route has both checks (server.ts line 386), and Alice (id 27) still read Bob's basket 8 (owner 28) with a 200 response. Some routes also check the token inside the handler instead of in middleware (/rest/user/change-password), so access rules are spread across the code.

## Decision

Add one entitlement middleware in App Service that runs before every handler that takes an object ID. It loads the object's owner, compares it with the user ID in the token, and allows the request only if they match or the caller has an admin role. Handlers no longer decide access on their own.

## Consequences

- Access rules live in one place, so a reviewer reads one file instead of 54 route lines.
- Every route that takes an object ID needs an owner lookup, which adds one database read per request.
- The middleware is now a single choke point. If it fails, it must fail closed (T-08).

## Validation

- Negative test: Alice's token on GET /rest/basket/8 must return 403. Today it returns 200 (`evidence/I-1/negative-bob-basket.json`).
- Positive test: Alice's token on her own basket 7 must still return 200 (`evidence/I-1/positive.txt`).
- Repeat the same pair for orders, cards and addresses before marking I-1 Validated.

## Residual risk

RR-01: until every route is moved to the middleware, handler-level checks remain and any route missed in the migration stays open. Owner James Mardi, review 2026-12-15.
