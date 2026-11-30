# Identity matrix

CPS 5981 01, Week 04

System: the OWASP Juice Shop deployment used in these labs (`bkimminich/juice-shop:v20.0.0`), run in
Docker, bound to `127.0.0.1:3000` and reached through SSH port forwarding. Also included are the
identities used to scan it (the ZAP lab) and to test it in this lab (Killercoda).

Seven identities: five non-human, two human. Owners are named by GitHub handle.

| ID | Identity | Kind | Owner | Credential | Can reach | Unused 90+ days |
| --- | --- | --- | --- | --- | --- | --- |
| ID-01 | Juice Shop application process (container from `bkimminich/juice-shop:v20.0.0`) | Non-human | Brago475 | None issued; runs inside its container | Its own database and uploaded files inside the container; listens only on 127.0.0.1:3000 | No (last run for Lab 2, September 2026) |
| ID-02 | Docker engine that runs the Juice Shop container | Non-human | Brago475 | Local Docker socket; anyone allowed to run Docker commands controls it | The Juice Shop container, its files and its port binding. It can restart the shop on every address instead of 127.0.0.1. | No |
| ID-03 | GitHub Actions workflow token (`GITHUB_TOKEN`) in the `Brago475/juice-shop_Mardi` ZAP baseline workflow | Non-human | Brago475 | Short-lived token issued by GitHub for each workflow run | The `juice-shop_Mardi` repository with the permissions set for that workflow; workflow artifacts | No (last run September 2026) |
| ID-04 | ZAP baseline scanner run by that workflow | Non-human | Brago475 | None; runs inside the workflow runner | Every page of the Juice Shop instance started inside the runner; writes the scan report as an artifact | No (last run September 2026) |
| ID-05 | ServiceAccount `ci-runner` in namespace `prod` (Lab 4 test cluster) | Non-human | Brago475 | Kubernetes ServiceAccount; used through impersonation in the test | `get` and `list` on pods in `prod` only. Refused Secrets (see `denied-action.md`). | No (created November 29, 2026) |
| ID-06 | Juice Shop built-in administrator account (`admin@juice-sh.op`) | Human | No person owns it; it ships with the Juice Shop image | Password set by Juice Shop's built-in seed data | Juice Shop admin pages, every customer account and every order | No (exists whenever the container runs) |
| ID-07 | Lab operator who starts and stops Juice Shop | Human | Brago475 | SSH sign-in | Starts and stops the Juice Shop container through ID-02; reaches `127.0.0.1:3000` through port forwarding | No |

The emergency identity `break-glass` is described in `break-glass.md`. It has no standing token, so
it is not listed as an active identity.

## Blast-radius check

This lab was done solo, so no peer team swapped matrices. The two blast-radius questions were asked
against this matrix by its own author, and the rows they changed are marked below as self-found
rather than quietly absorbed.

| Finding | Question | What was found | Rows affected |
| --- | --- | --- | --- |
| BR-01 (self-found) | What can it reach that is not listed? | Whoever can run Docker commands can restart Juice Shop with its port open on every address, not just 127.0.0.1. That would silently undo the compensating control behind Lab 3 WAIVER-01. Analysis Memo 4 covers this. | ID-02, ID-07 |
| BR-02 (self-found) | Whose owner is not a person? | The Juice Shop built-in administrator account has no owner. It comes with the image and nobody is paged if its password is used. This links to Lab 3 REQ-006 (no default credentials). | ID-06 |