# Unit 07: Blast-Radius Analysis

Predictions are from `injection-plan.md` (pushed in commit c8d2d26 before the first fault). Measurements are from `results/` and `observed-timeline.md`. All times are UTC.

## Predicted vs measured

| Experiment | Predicted failing | Measured failing | Gap |
|---|---|---|---|
| E1 Replica loss | none; about 2 s delay on some requests | none (100% 200 on all 4 endpoints); worst 2.03 s, about every 13 s | Matched. The 2 s retry came about every 13 s, not every 10 s |
| E2 Identity provider down | `/api/Products`, `/rest/admin/application-configuration`; fast failures under 2 s | `/api/Products`, `/rest/admin/application-configuration` (59% 200, 61 x 500); first failure instant, then about 2.0 s each | Endpoints matched. Latency was at the 2 s limit, not under it. The open browser page kept showing cached products, so a user did not see the outage until they acted |
| E3 Identity provider hung | `/api/Products`, `/rest/admin/application-configuration`; about 10 s, then 500 | `/api/Products` and `/rest/...` (48% 200: 50 x 500 after 10 s, 28 x 502), and `/` (78% 200, 33 x 502) | **Not predicted: `/` failed.** The edge marked both replicas down and returned 502 on every route except `/edge-health`, and failures continued 44 s after idp was unpaused |

**The finding:** the plan treated a hung identity provider as an API-only problem. Measured, it became a full outage. The edge's own failover settings (`max_fails=1`, `proxy_read_timeout 15s`) treated slow browser socket.io requests as replica failures and removed both replicas, so the control meant to protect availability took the whole shop down.

## Radius

- **Role (who was affected):** every user. Anonymous shoppers lost the product catalog (`/api/Products`). Admin and account routes (`/rest/...`) failed for everyone. In E3, users who only loaded the home page (`/`) also got 502. Monitoring that polls `/edge-health` saw nothing in any experiment.
- **Location (which services and data):** both Juice Shop replicas became unreachable for API calls, even though both were running. The catalog, stock quantities, languages, application configuration and challenge data were not served. No data was lost or changed; every failure was a failed read.
- **Time (for how long):** E2: 61 s of failed API calls (03:23:42Z to 03:24:42Z), each about 2 s. E3: API calls failed from 03:33:35Z, each user waited 10 s per call, `/` failed from 03:34:18Z, and the last failure was at 03:35:19Z, 44 s after idp was unpaused at 03:34:35Z.

## In a larger system

With 3 zones, 40 services and one identity provider, every service that checks identity on each request fails together, in every zone, the moment the identity provider fails. Health checks that do not test the identity provider stay green, so load balancers keep sending traffic to services that cannot answer. If the identity provider hangs instead of failing, every call holds a connection for the full timeout, which can exhaust connection pools across all 40 services. Failover rules like `max_fails=1` can then remove healthy instances in every zone at once, turning a partial outage into a total one.

## Task 4: One change to reduce the radius

**Decision:** serve the public catalog reads without identity, and refuse writes on those paths at the edge.

```
location = /api/Products         { limit_except GET { deny all; } proxy_pass http://juice; }
location = /rest/products/search { limit_except GET { deny all; } proxy_pass http://juice; }
```

**Why:** the product catalog is public data that anyone may read. Keeping the shop browsable while the identity provider is down is worth more than checking identity on data that needs no identity.

**Trade-off:** these two read paths now **fail open**: they are served even when identity cannot be checked. Every other `/api` and `/rest` route still **fails closed**: it is refused when identity cannot be checked. Anything the identity check adds beyond identity (blocking a bad client, rate limiting, audit) no longer applies to catalog reads. Writes to the two paths return 403 at the edge (checked with `POST /api/Products`), so the change cannot be used to create or change products.

Diff: `results/task4.diff`

### Re-measured (E2b)

E3 was the worse experiment, so E2b repeats it: `docker compose pause idp` for 60 s with the change in place. The event recorder was stopped after E3, as the lab steps require, so E2b does not appear in `docker-events.csv`. From `probe-E2b.csv`, idp was paused at about 03:47:09Z and unpaused at about 03:48:09Z.

| Endpoint | 200 rate in E3 (before) | 200 rate in E2b (after) | Worst latency in E2b |
|---|---|---|---|
| `/edge-health` | 100% | 100% | 0.00 s |
| `/` | 78% | 97% (5 x 502) | 0.02 s |
| `/api/Products` | 48% | 97% (5 x 502) | 0.03 s |
| `/rest/admin/application-configuration` | 48% | 63% (50 x 500, 5 x 502) | 10.01 s |

The 5 x 502 on `/`, `/api` and `/rest` happened at 03:46:42Z to 03:46:46Z, about 27 s before the pause, when a browser socket.io request timed out and both replicas were marked down (error.log 03:46:36 and 03:46:42). During the fault itself, `/api/Products` returned 200 on every probe with a worst latency of 0.03 s. `/rest/admin/...` still waited 10 s and failed, as intended.

## What the change did not fix

- **The shop page still showed "0 of 0" products** (`results/E2b-browser.png`). The catalog call worked (access.log: `/rest/products/search?q=` status=200 at 03:47:29Z), but the page also loads stock quantities from `/api/Quantitys/`, which still needs identity and returned 500 at 03:47:39Z. `/rest/languages`, `/rest/admin/application-version` and `/api/Challenges/` also failed. The probe calls only 4 routes, so it showed a fix that a real user did not get.
- **The replica cascade is unchanged.** `max_fails=1` with `proxy_read_timeout 15s` still lets one slow browser request remove a replica, which caused the 5 s of 502 on all routes before the E2b fault.
- **Admin and account routes still hang 10 s** before failing, because `/_auth` keeps `proxy_read_timeout 10s`.
- **`/edge-health` still returns a static 200**, so monitoring still cannot see any of these failures.
- **There is still one identity provider.** The change removes it from the catalog path only.
