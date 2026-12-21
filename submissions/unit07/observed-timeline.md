# Unit 07: Observed Timeline

Evidence: `results/probe-E1.csv`, `probe-E2.csv`, `probe-E3.csv`, `docker-events.csv`, `access.log`, `error.log`, `E2-browser.png`, `E3-browser.png`.
All times are UTC. Probe rows carry the time each request started. E1 ran on 2026-12-02; E2 and E3 ran on 2026-12-21. The edge listened on 127.0.0.1:8090 because 8080 was in use on the host.

## Timestamped events

| Time (UTC) | What happened | Source |
|---|---|---|
| 2026-12-02T03:56:39Z | juice-a kill, stop, die (E1 fault) | docker-events.csv |
| 2026-12-02T03:56:39Z | Requests sent to juice-a wait 2 s (connect timeout), then retry on juice-b and return 200 | probe-E1.csv |
| 2026-12-02T03:56:41Z | Edge marks juice-a "temporarily disabled" | error.log |
| 2026-12-02T03:56:53Z to 03:57:32Z | About every 13 s one request pays a 2 s retry while the edge re-tests juice-a | probe-E1.csv |
| 2026-12-02T03:57:39Z | juice-a start (E1 restore) | docker-events.csv |
| 2026-12-02T03:57:45Z | juice-a (172.28.7.11) serves traffic again | probe-E1.csv |
| 2026-12-21T03:23:41Z | idp kill (E2 fault) | docker-events.csv |
| 2026-12-21T03:23:42Z | idp stop, die | docker-events.csv |
| 2026-12-21T03:23:42Z | `/api/Products` and `/rest/admin/application-configuration` return 500; `/` and `/edge-health` stay 200 | probe-E2.csv |
| 2026-12-21T03:23:43Z | Failing requests now take about 2 s each (connect timeout to idp) | probe-E2.csv, error.log |
| 2026-12-21T03:24:42Z | idp start (E2 restore); last 500 | docker-events.csv, probe-E2.csv |
| 2026-12-21T03:24:43Z | `/api` and `/rest` return 200 | probe-E2.csv |
| 2026-12-21T03:33:10Z, 03:33:32Z | Browser socket.io requests time out at 15 s; edge disables juice-a, then juice-b, for 10 s each (before the fault) | error.log |
| 2026-12-21T03:33:34Z | idp pause (E3 fault) | docker-events.csv |
| 2026-12-21T03:33:35Z | `/api` and `/rest` requests hang 10 s, then return 500 | probe-E3.csv |
| 2026-12-21T03:34:17Z | socket.io timeout disables juice-b again | error.log |
| 2026-12-21T03:34:18Z | `/` returns 502 (no live upstreams); every route except `/edge-health` now fails | probe-E3.csv, error.log |
| 2026-12-21T03:34:35Z | idp unpause (E3 restore) | docker-events.csv |
| 2026-12-21T03:34:37Z | `/`, `/api` and `/rest` return 200 | probe-E3.csv |
| 2026-12-21T03:35:03Z | socket.io timeout disables a replica again | error.log |
| 2026-12-21T03:35:04Z to 03:35:19Z | `/`, `/api` and `/rest` return 502 for about 16 s after recovery | probe-E3.csv |
| 2026-12-21T03:35:20Z | All routes return 200 | probe-E3.csv |

## E1: Replica loss, per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure |
|---|---|---|---|---|---|
| `/edge-health` | 149 | 100% | 0.00 s | none | none |
| `/` | 149 | 100% | 2.01 s | none | none |
| `/api/Products` | 149 | 100% | 2.03 s | none | none |
| `/rest/admin/application-configuration` | 149 | 100% | 2.01 s | none | none |

## E2: Identity provider down, per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure |
|---|---|---|---|---|---|
| `/edge-health` | 149 | 100% | 0.00 s | none | none |
| `/` | 149 | 100% | 0.02 s | none | none |
| `/api/Products` | 149 | 59% (61 x 500) | 2.01 s | 03:23:42Z | 03:24:42Z |
| `/rest/admin/application-configuration` | 149 | 59% (61 x 500) | 2.00 s | 03:23:42Z | 03:24:42Z |

## E3: Identity provider hung, per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure |
|---|---|---|---|---|---|
| `/edge-health` | 149 | 100% | 0.00 s | none | none |
| `/` | 149 | 78% (33 x 502) | 0.01 s | 03:34:18Z | 03:35:19Z |
| `/api/Products` | 149 | 48% (50 x 500, 28 x 502) | 10.01 s | 03:33:35Z | 03:35:19Z |
| `/rest/admin/application-configuration` | 149 | 48% (50 x 500, 28 x 502) | 10.01 s | 03:33:35Z | 03:35:19Z |

## What alerted, what did not, and how long each took

- `/edge-health` returned 200 on all 447 probes across E1, E2 and E3. It is a static `return 200` and checks nothing behind the edge. An uptime monitor polling it would never have fired, including during the E3 window when every other route failed.
- No alerting is configured. Every failure was found only by reading the probe CSVs and the logs after the run.
- E1: no request failed. The only signal was a 2 s latency spike in the probe and a "temporarily disabled" warning in error.log at 03:56:41Z, 2 s after the stop.
- E2: the probe saw 500 in the same second as the stop (03:23:42Z). error.log recorded "connection refused" in the same second.
- E3: the first hung request started at 03:33:35Z but did not return its 500 until about 03:33:45Z. Detection was 10 s slower than E2 because the edge waits the full `proxy_read_timeout 10s` on `/_auth` before it fails.
- E3 also produced a second failure the plan did not cover: 502 on all routes from 03:34:18Z, and again for 16 s after recovery, caused by browser socket.io timeouts tripping `max_fails=1` on both replicas.

## What a user saw

- E2 (`E2-browser.png`, about 03:24:28Z): the page that was already open still showed the full product grid. The browser showed a cached copy; the probe shows every `/api` and `/rest` call failing at that time. The page looked healthy, but any new action would have failed.
- E3 (`E3-browser.png`, about 03:33:56Z, after a hard reload): the page frame loaded, but the product list showed "0 of 0", the icon font did not load and the browser was still loading. No error message was shown to the user.

## Log evidence

E1 (error.log):
`2026/12/02 03:56:41 [warn] upstream server temporarily disabled while connecting to upstream ... upstream: "http://172.28.7.11:3000/rest/admin/application-configuration"`

E2 (error.log, then access.log):
`2026/12/21 03:23:42 [error] connect() failed (111: Connection refused) ... subrequest: "/_auth", upstream: "http://172.28.7.20:8081/validate"`
`2026-12-21T03:23:45+00:00 "GET /api/Products HTTP/1.1" status=500 upstream=- ustatus=- rt=2.002`

E3 (error.log, then access.log):
`2026/12/21 03:34:10 [error] upstream timed out (110: Operation timed out) while reading response header from upstream ... subrequest: "/_auth"`
`2026/12/21 03:34:10 [error] auth request unexpected status: 504 while sending to client`
`2026-12-21T03:33:45+00:00 "GET /api/Products HTTP/1.1" status=500 upstream=- ustatus=- rt=10.001`
`2026-12-21T03:34:18+00:00 "GET / HTTP/1.1" status=502 upstream=juice ustatus=502 rt=0.000`
