# Denied-action test

CPS 5981 01, Week 04

**Environment:** Killercoda Kubernetes playground, Kubernetes v1.37.1, two nodes (controlplane, node01)
**Date:** November 30, 2026 (UTC)

## The identity and the action

- **Identity:** ServiceAccount `ci-runner` in namespace `prod`, a non-human identity standing in for a build pipeline
- **What it legitimately needs:** read pods in `prod` (Role `ci-reader`: verbs `get`, `list` on `pods`)
- **Attempted:** list Secrets in `prod`, which it should not be able to do

## Prediction (recorded before anything was run)

Denied. ci-runner is bound only to Role ci-reader, which allows get and list on pods. Nothing grants
it access to secrets, and Kubernetes RBAC refuses anything not explicitly allowed.

**Result:** the prediction was correct. Configuration and enforcement agreed.

## Setup commands

```
kubectl create namespace prod
kubectl create serviceaccount ci-runner -n prod
kubectl create role ci-reader -n prod --verb=get,list --resource=pods
kubectl create rolebinding ci-reader-binding -n prod --role=ci-reader --serviceaccount=prod:ci-runner
```

## Configuration check (not proof)

```
$ kubectl auth can-i list secrets -n prod --as=system:serviceaccount:prod:ci-runner
no
```

This only reports what the policy says. It is not evidence that the API server enforces it.

## Enforcement: the refusal, verbatim

```
$ date -u
Mon Nov 30 03:42:33 UTC 2026
$ kubectl get secrets -n prod --as=system:serviceaccount:prod:ci-runner
Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:prod:ci-runner" cannot list resource "secrets" in API group "" in the namespace "prod"
```

## Audit log line

The playground does not have API server audit logging turned on by default. It was turned on before
the attempt by adding `--audit-policy-file` and `--audit-log-path` to
`/etc/kubernetes/manifests/kube-apiserver.yaml`, with a policy that records every request at
Metadata level. The line below is the recorded decision for the refused request, found with:

```
grep '"code":403' /var/log/kubernetes/audit/audit.log | grep 'ci-runner' | grep '"resource":"secrets"' | tail -1
```

```
{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"Metadata","auditID":"3f1e1cf5-436c-4d4e-b400-12c40b1a3fb2","stage":"ResponseComplete","requestURI":"/api/v1/namespaces/prod/secrets?limit=500","verb":"list","user":{"username":"kubernetes-admin","groups":["kubeadm:cluster-admins","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["X509SHA256=0287a0652c87cc20643477eb4d26addd3be052ee0d1560f2abe0f8993675b8a5"]}},"impersonatedUser":{"username":"system:serviceaccount:prod:ci-runner","groups":["system:serviceaccounts","system:serviceaccounts:prod","system:authenticated"]},"authenticationMetadata":{"impersonationConstraint":"impersonate:serviceaccount"},"sourceIPs":["172.30.1.2"],"userAgent":"kubectl/v1.37.1 (linux/amd64) kubernetes/f78e722","objectRef":{"resource":"secrets","namespace":"prod","apiVersion":"v1"},"responseStatus":{"metadata":{},"status":"Failure","message":"secrets is forbidden: User \"system:serviceaccount:prod:ci-runner\" cannot list resource \"secrets\" in API group \"\" in the namespace \"prod\"","reason":"Forbidden","details":{"kind":"secrets"},"code":403},"requestReceivedTimestamp":"2026-11-30T03:42:33.274927Z","stageTimestamp":"2026-11-30T03:42:33.275830Z","annotations":{"authorization.k8s.io/decision":"forbid","authorization.k8s.io/reason":""}}
```

**What this line shows:**

- **Who:** `system:serviceaccount:prod:ci-runner` (as `impersonatedUser`)
- **What:** `list` on `secrets` in namespace `prod`
- **When:** `2026-11-30T03:42:33Z`, the same second as the refusal
- **Decision:** `"authorization.k8s.io/decision":"forbid"`, response code `403`

**Note on impersonation:** the command used `--as`, so the log records the caller as `kubernetes-admin`
impersonating `ci-runner`. The authorization decision was made for `ci-runner`. A stricter test would
sign in with a token issued to `ci-runner` itself, so that no administrator credential is involved.

## Legitimate action re-run

```
$ kubectl get pods -n prod --as=system:serviceaccount:prod:ci-runner
No resources found in prod namespace.
```

Allowed, not refused. The Role grants exactly what was intended and nothing more. This is least
privilege, not a broken deployment.

**Status:** PROVED