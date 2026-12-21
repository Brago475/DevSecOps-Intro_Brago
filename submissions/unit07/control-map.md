# Unit 07: Control Map

Configuration lines are from `labs/unit07/edge/nginx.conf` (baseline, before Task 4) and `labs/unit07/docker-compose.yml`. Evidence is in `results/` and `observed-timeline.md`.

| # | Observed behavior | Control that produced it | Layer | Depends on | Logged? |
|---|---|---|---|---|---|
| 1 | E1: all 4 endpoints stayed at 200 while juice-a was stopped; traffic moved to juice-b | `upstream juice { server juice-a ...; server juice-b ...; }` with `proxy_next_upstream error timeout http_502 http_503` | Availability | Edge, both replicas | Yes: error.log "upstream server temporarily disabled" for 172.28.7.11 |
| 2 | E1: requests sent to the stopped replica waited 2 s, and about every 13 s one request paid that 2 s again | `proxy_connect_timeout 2s` with `max_fails=1 fail_timeout=10s` | Recovery | Edge | Yes: error.log "upstream timed out while connecting to upstream" |
| 3 | E2 and E3: every `/api` and `/rest` request failed, on both replicas | `auth_request /_auth` in `location /api/` and `location /rest/` | Authentication | idp (one instance, shared by both replicas) | Yes: access.log status=500, error.log "auth request unexpected status" |
| 4 | E2: the first failure was instant (connection refused), later failures took about 2 s each | `proxy_connect_timeout 2s` in `location = /_auth` | Authentication | idp | Yes: error.log "connect() failed (111)", then "timed out while connecting" to 172.28.7.20:8081 |
| 5 | E3: every `/api` and `/rest` request hung 10 s, then failed | `proxy_read_timeout 10s` in `location = /_auth` | Recovery | idp | Yes: error.log "upstream timed out while reading response header", access.log rt=10.001 |
| 6 | `/edge-health` returned 200 on all 447 probes in E1, E2 and E3, including while every other route failed | `location = /edge-health { access_log off; return 200 "edge ok\n"; }` | Detection | Edge only (checks nothing behind it) | No: `access_log off` |
| 7 | E2 and E3: `/` stayed 200 until the E3 replica cascade | `location / { proxy_pass http://juice; }` with no `auth_request` | Containment | Both replicas | Yes: access.log |
| 8 | E3: `/`, `/api` and `/rest` returned 502 "no live upstreams" from 03:34:18Z, and again for 16 s after recovery | `proxy_read_timeout 15s` with `max_fails=1 fail_timeout=10s`: browser socket.io long-poll requests timed out at 15 s and marked each replica down for 10 s | Availability | Edge upstream state, shared by every route | Yes: error.log 105 "no live upstreams" during E3, every replica disable on a `/socket.io/` request |
| 9 | Stopped or paused containers stayed down for the full 60 s and came back only by the restore command | `restart: "no"` on every service | Recovery | Operator | Yes: docker-events.csv |
| 10 | Only u07 containers changed state during any experiment | Compose project `name: u07`, fault commands run as `docker compose` in `labs/unit07`, event recorder filtered to `com.docker.compose.project=u07` | Containment | Docker Engine | Yes: docker-events.csv lists only u07 containers |
| 11 | Nothing outside the host could reach the target during the faults | `ports: - "127.0.0.1:8090:80"` on edge only | Containment | Host network | Not logged |

## Independence verdict (vendor, failure mode, operator)

The two replicas are redundant, but they are not independent.

- **Vendor:** both run the same image, `bkimminich/juice-shop:v20.0.0`. The edge and idp both run `nginx:stable-alpine`. A defect in either image reaches both copies at once.
- **Failure mode:** E1 shows the replicas survive one container crash. E2 and E3 show that losing the single idp fails both replicas the same way at the same second, because both sit behind the same `auth_request /_auth`. E3 also shows a second shared failure mode: the edge keeps one upstream health state for both replicas, and one setting (`max_fails=1`) marked both down within seconds of each other.
- **Operator:** one compose file, one host, one Docker Engine, one network (172.28.7.0/24) and one operator control all four containers. A single `docker compose down`, a host restart or a bad edit to `nginx.conf` takes out both replicas together.

Shared dependencies: idp, edge (nginx and its upstream state), image, host, Docker Engine, network, compose file and operator. The replicas are independent only for the failure E1 tested: one Juice Shop process stopping.

## Control that slowed or endangered recovery

`max_fails=1 fail_timeout=10s` combined with `proxy_read_timeout 15s`. Any request that takes longer than 15 s, including a normal socket.io long-poll from an open browser tab, counts as a replica failure and removes that replica for 10 s. During E3 this removed both replicas, turned an API-only outage into a full outage (502 on `/` as well), and kept the shop down for 16 s after idp had already recovered (03:35:04Z to 03:35:19Z).

Second: `proxy_read_timeout 10s` on `/_auth` made every API call during E3 hold a connection for 10 s before failing, so users waited and still got an error. `/edge-health` gave no signal at any point, so nothing in the system would have started a recovery on its own.
