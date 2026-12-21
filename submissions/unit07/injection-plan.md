# Unit 07 Fault Injection Plan

- Student: James Mardi
- Environment: Docker Engine (Linux), in its own isolated lab environment
- Target: labs/unit07 (compose project u07), edge on 127.0.0.1:8090 only, nonproduction. Port 8090 is used instead of 8080 because 8080 was in use.
- Written before any fault was injected.
- Edited 2026-12-21 to remove environment details from the Environment, Target and Scope lines only. All predictions are unchanged from commit c8d2d26, pushed 2026-12-01T22:52:30-05:00, before the first fault at 2026-12-02T03:56:39Z.

## Steady state

Measured with probe.sh for 30 seconds (results/probe-baseline.csv): 4 of 4 endpoints returned 200 on every tick (120 of 120 requests), slowest request 0.029 s, and requests alternated between juice-a (172.28.7.11) and juice-b (172.28.7.12).

## Experiments

### E1 Replica loss

| Item | Plan |
|---|---|
| Fault | docker compose stop juice-a for 60 s |
| Restore | docker compose start juice-a |
| Hypothesis | If juice-a stops, all 4 endpoints keep returning 200, because proxy_next_upstream error timeout retries juice-b. About once every 10 s a request waits about 2 s, because proxy_connect_timeout is 2s and fail_timeout=10s lets nginx try juice-a again. |
| Predicted failing endpoints | none |
| Predicted worst latency / user effect | About 2 s on some requests. Users see a short delay, no errors. |
| Expected detection | Probe latency only. /edge-health stays 200. error.log should show connect errors to juice-a. No alert. |
| Abort condition | Stop and restore if any container outside project u07 changes state, the host stops responding, or any endpoint returns errors for more than 30 s. |

### E2 Shared identity provider down

| Item | Plan |
|---|---|
| Fault | docker compose stop idp for 60 s |
| Restore | docker compose start idp |
| Hypothesis | If idp stops, every /api and /rest call fails with 500, because both locations use auth_request /_auth and there is no fallback. / and /edge-health stay 200 because they do not use auth_request. The two replicas do not help, because both depend on the same idp. |
| Predicted failing endpoints | /api/Products, /rest/admin/application-configuration |
| Predicted worst latency / user effect | Fast failures (under 2 s, proxy_connect_timeout 2s). The shop page loads but shows no products and logged-in actions fail. |
| Expected detection | Probe shows 500 within 1 tick. /edge-health stays 200, so an uptime monitor polling it would not alert. error.log should show auth request errors. |
| Abort condition | Stop and restore if any container outside project u07 changes state, the host stops responding, or / or /edge-health also start failing. |

### E3 Shared identity provider hung

| Item | Plan |
|---|---|
| Fault | docker compose pause idp for 60 s |
| Restore | docker compose unpause idp |
| Hypothesis | If idp is paused, its address still exists but nothing answers, so each /api and /rest call waits for proxy_read_timeout 10s in /_auth and then fails with 500. A hung dependency is worse than a dead one, because users wait 10 s per call before the error. |
| Predicted failing endpoints | /api/Products, /rest/admin/application-configuration |
| Predicted worst latency / user effect | About 10 s per API call, then 500. The page loads but spins on every API call. |
| Expected detection | Probe shows 500 with about 10 s latency. /edge-health stays 200. error.log should show upstream timed out for /_auth. No alert. |
| Abort condition | Stop and restore if any container outside project u07 changes state, the host stops responding, or the fault runs longer than 90 s. |

## Scope and safety

Target is only the compose project u07 (juice-a, juice-b, idp, edge), run with Docker in its own isolated lab environment. Out of scope: every container outside project u07 and any network address other than 127.0.0.1. Every fault command names a u07 service through docker compose in labs/unit07, so it cannot touch anything else. docker-events.csv is filtered to label com.docker.compose.project=u07 and is checked after each run to confirm only u07 containers changed state.
