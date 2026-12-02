# Architecture v2: CPS5981 Reference System (Unit 05)

Owner: James Mardi
Diagram: `architecture-v2.png`
Model: `threat-model.json` (Threat Dragon 2.6.2)
Date: 2026-12-01

## Elements

| Type | Element | Boundary |
|------|---------|----------|
| Actor | Internet user | TB-1 |
| Actor | Developer | TB-1 |
| Actor | Payment API (out of scope) | EXT |
| Process | Actions workflow | TB-2 |
| Process | App Service | TB-4 |
| Store | Repository | TB-2 |
| Store | Container registry | TB-3a |
| Store | Key Vault | TB-3 |
| Store | Azure SQL | TB-4 |

## Trust boundaries

| ID | Boundary | Why it is a boundary |
|----|----------|----------------------|
| TB-1 | Internet | Callers are untrusted and unauthenticated until proven otherwise |
| TB-2 | GitHub organization and pipeline | Code and workflow runs, controlled by repo permissions and the ruleset |
| TB-3 | Azure subscription | Controlled by Azure identities and roles |
| TB-3a | Artifact registry | Holds the images that will run in production |
| TB-4 | App VNet | Runtime, where customer data lives |
| EXT | Payment API | A third party we do not control |

## Data flows

| ID | Flow | Crosses |
|----|------|---------|
| F1 | Internet user to App Service, HTTPS request | TB-1 to TB-4 |
| F2 | Developer to Repository, git push over SSH | TB-1 to TB-2 |
| F2b | Repository to Actions workflow, checkout over HTTPS | Inside TB-2 |
| F3 | Actions workflow to Container registry, OIDC token plus HTTPS push | TB-2 to TB-3a |
| F4 | Container registry to App Service, pull by digest | TB-3a to TB-4 |
| F5a | App Service to Key Vault, secret read | TB-4 to TB-3 |
| F5b | App Service to Azure SQL, query over TDS with TLS | Inside TB-4 |
| F6 | App Service to Payment API, payment call | TB-4 to EXT |
| F6b | Payment API to App Service, webhook | EXT to TB-4 |

## Choke points

A choke point is one place every request of a kind must pass, so one control covers all of them.

| Choke point | What passes through | Control | Status |
|-------------|---------------------|---------|--------|
| Central auth middleware in App Service | Every F1 request | Identity check today; entitlement check planned (ADR-011) | Identity only. I-1 Open (violated) |
| Pull request plus required check on main | Every change that reaches the pipeline (F2) | Ruleset protect-main (ADR-015) | Validated (I-3) |
| Pipeline identity | Every image push and deploy (F3, F4) | OIDC bound to repo and branch, deploy by digest (ADR-014) | Untested (I-2, I-4) |
| Container registry | Every image that runs | Only pipeline can push; app pulls by digest (ADR-014) | Untested (I-4) |

The app choke point only works if every route goes through it. The 5.6 audit found 54 route lines with no central check on the line, so today the middleware is a partial choke point, not a full one.

## Entry points reconciled with 5.3

The v1 DFD showed all internet traffic as one flow, F1. The 5.3 work found 24 public, 12 authenticated, 3 admin-named and 15 unclear entry points behind that one flow (`attack-surface.md`). The entry points that carry their own risk were added to F1 as separate threats:

| Entry point | Threat |
|-------------|--------|
| /rest/basket/:id | T-01 |
| /rest/admin/* | T-10 |
| /ftp | T-13 |
| /metrics | T-14 |
| /rest/track-order/:id, /api/Quantitys | T-15 |
| /redirect | T-16 |

## Changes from Units 2 to 4 and mismatches found

Sources: Unit 2 `assurance/week02/dfd-v1.0.mmd` and `trust-boundaries.md`, Unit 2 Threagile model `labs/lab2/threagile-model.yaml`, Unit 3 `assurance/week03/srs-v1.0.md`, Unit 4 `assurance/week04/identity-matrix.md`.

| # | Source | Earlier model said | v2 says | Resolution |
|---|--------|--------------------|---------|------------|
| M-1 | Unit 2 DFD, Unit 3 SRS | TB-1 to TB-4 meant browser and app server boundaries. REQ-007 to REQ-012 cite "TB-2 (Application server to browser)". | TB-2 is now the GitHub pipeline. | Resolved by the ID mapping table below. Unit 3 requirements keep their old IDs and are read through this table. |
| M-2 | Unit 2 trust-boundaries.md, REQ-018 | Application server to Data store was a trust boundary (Unit 2 TB-3). | App Service and Azure SQL are both inside TB-4, so F5b crosses no boundary. | Resolved: F5b is still treated as a control point. T-09 requires a least privilege DB user, so REQ-018 (add-only logs) still has an enforcement point. |
| M-3 | Unit 2 DFD | Separate Login service process and a Photo wall uploads store. | One App Service process. No uploads store. | Resolved by mapping: login is a route on F1 (/rest/user/login, `attack-surface.md` row 1). Uploads live on the App Service file system, which Juice Shop's own model shows as Local File System. File serving risk is T-13 (/ftp). |
| M-4 | Unit 3 REQ-010, REQ-011 | Staff and fulfillment roles read customer orders. | No staff actor. All users arrive on F1. | Resolved: staff requests are F1 traffic, and order access is covered by I-1 (object ownership, ADR-011). Separate role actors are listed for v3. |
| M-5 | Unit 4 ID-06, Unit 3 REQ-006 | Built-in admin account with no owner. | No admin actor. | Resolved: admin routes are T-10 and I-5 (ADR-018). The unowned account is assigned to James Mardi, review 2026-12-15. |
| M-6 | Unit 4 BR-01 (ID-02) | Anyone who runs Docker can rebind the app from 127.0.0.1 to every address. | Runtime is App Service. Only the pipeline deploys. | Resolved: the only path to change what runs is the pipeline identity (I-2, ADR-014). |
| M-7 | Unit 4 ID-03 | GITHUB_TOKEN in a scan workflow. No deploy identity. | Pipeline identity with OIDC to Azure. | Resolved: added as F3 with T-03 and T-07 (ADR-014). |
| M-8 | Unit 3 REQ-003 | Orders must wait for the payment step. No payment provider in the Unit 2 DFD. | EXT boundary with F6 and F6b. | Resolved: added T-11, T-12 and I-7. |
| M-9 | Unit 2 Threagile model | App links were plain HTTP, and a "Direct to App" link skipped the reverse proxy. | Flows marked HTTPS. Only F1 reaches App Service. | Resolved in the model. No TLS test was run, so this stays in the evidence gap table (`threat-register.md`). |

### Boundary ID mapping

| Unit 2 and 3 ID | Meaning | v2 equivalent |
|-----------------|---------|---------------|
| TB-1 | Browser to Application server | F1 inbound, TB-1 to TB-4 |
| TB-2 | Application server to Browser | F1 response, TB-4 to TB-1 |
| TB-3 | Application server to Data store | F5b, inside TB-4 (see M-2) |
| TB-4 | Data store to Browser (photo wall) | F1 response from App Service (see M-3) |

## Comparison with Juice Shop's own threat model

Juice Shop ships a Threat Dragon v1 model. Source: `evidence/lab5.1-juice-shop-model-compare.txt`.

| Item | Juice Shop model | This model (v2) |
|------|------------------|-----------------|
| Actors | Accounting, Admin, B2B and B2C customer browsers, Google | Internet user, Developer, Payment API |
| Processes | Angular front end, Application, B2B API | Actions workflow, App Service |
| Stores | Local File System, MarsDB, SQLite | Repository, Container registry, Key Vault, Azure SQL |
| Threats | 0 | 17 |
| Pipeline and deploy | Not modeled | Modeled (TB-2, TB-3a) |

The Juice Shop model splits users by role, which this model does not (see M-4). The Juice Shop model has no threats and no build or deploy path, so it cannot show supply chain risk.
