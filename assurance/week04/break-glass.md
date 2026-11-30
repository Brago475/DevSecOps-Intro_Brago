# Break-glass procedure

CPS 5981 01, Week 04

**Covers:** emergency read access to Secrets in namespace `prod`, the exact action that
`denied-action.md` proved is refused for `ci-runner`. Normal access stays denied. This procedure
is the only approved way around that refusal.

## The four fields

| Field | Value |
| --- | --- |
| **Who authorizes** | Brago475 |
| **Time box** | 1 hour. The access is a token issued with `--duration=1h` and stops working by itself when it expires. |
| **Alerts whom** | Brago475, through the API server audit log entry for the token request. No automatic notification exists yet, so the alert is a manual log check (see findings). |
| **Last exercised** | Never |

## Setup (done once, ahead of time)

A separate identity holds the emergency permission, so `ci-runner` itself is never widened.
It has no standing token, so it cannot be used until someone issues one.

```
kubectl create serviceaccount break-glass -n prod
kubectl create role secret-reader -n prod --verb=get --resource=secrets
kubectl create rolebinding break-glass-binding -n prod --role=secret-reader --serviceaccount=prod:break-glass
```

## Use (during an incident only)

1. The person who needs access states the incident and the single secret they need.
2. Brago475 approves and issues a one-hour token:
   ```
   kubectl create token break-glass -n prod --duration=1h
   ```
3. The secret is read with that token. Only `get` on a named secret is allowed, not `list`.
4. After use, the audit log is searched for the `break-glass` identity, and the time, user and
   reason are written into the incident notes.
5. The token expires on its own after one hour. Nothing has to be removed by hand.

## Findings

- **No automatic alert.** Use of the break-glass identity is recorded in the audit log, but nobody
  is notified at the moment it happens. A log watch that sends an email on any `break-glass` entry
  would close this gap.
- **Same person authorizes and uses.** This lab was done solo, so Brago475 is both the authorizer
  and the likely user. In a team, the authorizer should be a different person from the one using
  the access.
- **Never tested.** The procedure has not been exercised. A break-glass path nobody has used is a
  plan, not a proven capability. The first test should happen before it is needed.