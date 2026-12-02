# Attack Surface: Juice Shop (Unit 05)

Owner: James Mardi
Target: OWASP Juice Shop, commit bbcf269, run on the lab server at 127.0.0.1:3000
Date: 2026-12-01

## 5.3 Sources used

| # | Source | What it found | Evidence |
|---|--------|---------------|----------|
| 1 | OWASP ZAP baseline (AJAX spider, passive) | 19 URIs | `evidence/lab5.3/zap-uris.txt`, `zap-baseline.html` |
| 2 | Front-end JS bundle (route strings) | 41 API routes | `evidence/lab5.3/routes.txt` |
| 3 | Unauthenticated probing of the 41 routes plus 15 extra paths | Status code per route | `evidence/lab5.3/unauth-status.tsv`, `evidence/lab5.6/extra-probes.tsv` |
| 4 | Browser DevTools HAR (logged-in session) | 13 requests with methods | `evidence/lab5.3/devtools.tsv` |

No single source found everything. ZAP found /ftp, /redirect, /socket.io and robots.txt, which are not in the JS bundle. The bundle found 41 API routes, but ZAP only crawled 2 of them. DevTools was the only source that showed POST methods and real IDs such as /rest/basket/6.

## 5.3 Entry point table

"In DFD v1" means the first DFD showed this entry point as its own flow or threat. "Added" means it was added to the model after this work (see `threat-register.md`).

| # | Method | Entry point | Exposure | Unauth status | Data accepted | In DFD v1 |
|---|--------|-------------|----------|---------------|---------------|-----------|
| 1 | POST | /rest/user/login | Public | 500 (no body) | Email, password (JSON) | Yes (F1) |
| 2 | POST | /api/Users | Public | Not probed with body | Registration JSON (email, password, role) | Yes (F1) |
| 3 | GET | /rest/products/search | Public | 200 | Query string `q` | Yes (F1) |
| 4 | GET | /api/Products | Public | 200 | None | Yes (F1) |
| 5 | GET | /rest/basket/:id | Authenticated | 401 | Basket ID in path | Yes, T-01 |
| 6 | POST | /api/BasketItems | Authenticated | 401 | ProductId, BasketId, quantity | Yes (F1) |
| 7 | GET | /api/Cards | Authenticated | 401 | None (payment cards returned) | Yes (F1) |
| 8 | GET | /api/Addresss | Authenticated | 401 | None (addresses returned) | Yes (F1) |
| 9 | GET | /rest/wallet/balance | Authenticated | 401 | None | Yes (F1) |
| 10 | GET | /api/Users | Authenticated | 401 | None (user list returned) | Yes (F1) |
| 11 | GET | /rest/admin/application-configuration | Public | 200 | None | Added, T-10 |
| 12 | GET | /rest/admin/application-version | Public | 200 | None | Added, T-10 |
| 13 | GET | /ftp | Public | 200 | File name in path | Added, T-13 |
| 14 | GET | /metrics | Public | 200 | None | Added, T-14 |
| 15 | GET | /rest/track-order/:id | Public | 200 | Order ID in path | Added, T-15 |
| 16 | GET | /api/Quantitys | Public | 200 | None (stock levels) | Added, T-15 |
| 17 | GET | /redirect | Public | 500 (no `to` value) | Target URL in `to` | Added, T-16 |
| 18 | GET | /api-docs | Public | 301 | None | No |
| 19 | GET | /rest/memories | Public | 200 | None (user photo posts) | No |
| 20 | POST | /api/Feedbacks | Public | 200 on GET | Comment, rating, captcha | Yes (F1) |
| 21 | GET | /socket.io/ | Public | 400 (no handshake) | WebSocket frames | No |
| 22 | PUT | /api/Products/:id | Public (check commented out) | Not probed (write) | Product JSON | No |

## 5.3 Counts

Based on the 41 bundle routes plus the 15 extra probes, with duplicates removed:

| Class | Count | How it was decided |
|-------|-------|--------------------|
| Public (200 or 301 with no token) | 24 | 15 from the 41 routes, plus 9 new from the extra probes |
| Authenticated (401 with no token) | 12 | 11 from the 41 routes, plus /rest/basket/:id |
| Admin-named | 3 | /rest/admin, application-version, application-configuration. 2 of the 3 answer 200 with no token |
| Unclear (500 or 400 with no token) | 15 | The request reached the handler without a 401, so there is no gate in front. Each needs a reviewer to read it |

A 500 with no token is not "safe". It means the request got past every middleware and failed inside the handler.

## 5.6 Choke point audit

Central check counts in `server.ts` (commit bbcf269, `evidence/lab5.6/check-counts.txt`):

| Check | Count | What it does (lib/insecurity.ts) |
|-------|-------|-----------------------------------|
| security.isAuthorized() | 24 | Verifies the JWT signature only. Proves who you are, not what you own |
| security.appendUserId() | 18 | Adds the caller's user ID to the request. The handler must still compare it to the object owner |
| security.denyAll() | 17 | JWT check with a random secret, so every token fails |
| security.isAccounting() | 3 | Requires the accounting role |
| security.updateAuthenticatedUsers() | 1 | Tracks logged-in users |

Route lines with no central check on the line itself: 54 (`evidence/lab5.6/unmediated-candidates.txt`), out of 117 route lines (`all-route-lines.txt`).

## 5.6 Route classification

Classes: 1 Public by design, 2 Exposed and should be gated, 3 Identity only, 4 Identity plus owner ID passed to the handler, 5 Role-restricted or denied.

| # | Route | Class | Evidence |
|---|-------|-------|----------|
| 1 | GET /api/Products | 1 Public by design | 200 unauth |
| 2 | GET /rest/products/search | 1 Public by design | 200 unauth, server.ts line 639 |
| 3 | GET /api/Challenges | 1 Public by design | 200 unauth |
| 4 | GET /api/SecurityQuestions | 1 Public by design | 200 unauth |
| 5 | GET /rest/captcha | 1 Public by design | 200 unauth |
| 6 | POST /rest/user/login | 1 Public by design | server.ts line 633, no check |
| 7 | GET /ftp | 2 Exposed, should be gated | 200 unauth |
| 8 | GET /metrics | 2 Exposed, should be gated | 200 unauth |
| 9 | GET /rest/admin/application-configuration | 2 Exposed, should be gated | 200 unauth, server.ts line 644 |
| 10 | GET /rest/admin/application-version | 2 Exposed, should be gated | 200 unauth, server.ts line 643 |
| 11 | GET /rest/track-order/:id | 2 Exposed, should be gated | 200 unauth for order 1 |
| 12 | GET /rest/memories | 2 Exposed, should be gated | 200 unauth |
| 13 | PUT /api/Products/:id | 2 Exposed, should be gated | isAuthorized line is commented out, server.ts line 400 |
| 14 | GET /rest/basket/:id | 3 Identity only (in effect) | isAuthorized plus appendUserId at line 386, but Alice (27) read Bob's basket 8 (owner 28). The handler ignores the owner. `evidence/I-1/` |
| 15 | GET /api/Complaints | 3 Identity only | isAuthorized, server.ts line 411 |
| 16 | POST /api/Complaints | 3 Identity only | isAuthorized, server.ts line 412 |
| 17 | GET /rest/user/change-password | 3 Identity only | 401 unauth, but the token check is inside the handler, not central (line 634) |
| 18 | POST /api/BasketItems | 4 Owner ID passed | appendUserId, line 457 |
| 19 | GET /api/Cards | 4 Owner ID passed | appendUserId, line 469 |
| 20 | GET /api/Addresss | 4 Owner ID passed | appendUserId, line 479 |
| 21 | GET /rest/wallet/balance | 4 Owner ID passed | appendUserId, line 664 |
| 22 | PUT /api/Quantitys/:id | 5 Role or deny | isAccounting plus IpFilter, line 461 |
| 23 | GET /rest/order-history/orders | 5 Role or deny | isAccounting, line 662 |
| 24 | DELETE /api/Products/:id | 5 Role or deny | denyAll, line 401 |
| 25 | PUT and DELETE /api/Users/:id | 5 Role or deny | denyAll, lines 396 and 397 |

Class 4 is not proof of entitlement. The basket route also has appendUserId and still leaked Bob's basket, so each class 4 handler needs its own negative test before it can be called safe.

## Reviewer must-read

54 route lines have no central check on the line. Some are covered by an `app.use` prefix earlier in `server.ts` (for example /rest/basket at line 386), and some check the token inside the handler (/rest/user/change-password). A reviewer must read all 54 to know which is which, because the code does not show it in one place. Of these, the 7 class 2 routes above are confirmed open with no token. The 4 class 4 routes are also must-read, because appendUserId alone did not stop the basket IDOR.

## Identity versus entitlement

`isAuthorized()` only proves the caller holds a valid token, and `appendUserId()` only passes the caller's ID along, so neither one answers "may you touch this object". The basket test shows the gap: Alice's valid token returned Bob's basket 8 with a 200, so a central identity check without an ownership comparison is not access control (T-01, I-1 Open, violated).

## Recommendation: reduce the surface

Remove or gate the class 2 routes rather than defending them one by one:

- Remove public /ftp, and require auth plus an admin role on /metrics and /rest/admin/* (ADR-018).
- Restore a role check on PUT /api/Products/:id (ADR-018).
- Add a central entitlement check that compares the caller to the object owner for every route that takes an object ID (ADR-011).
- Move handler-level token checks into central middleware so a reviewer can see access rules in one place.