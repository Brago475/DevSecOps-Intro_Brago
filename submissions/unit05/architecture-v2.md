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
| Central auth middleware in App Service | Every F1 request | Identity check today; entitlement check planned (ADR-011) | Identity only. I-1 Violated |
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

## Differences from the earlier models (findings)

| # | Earlier model | v2 | Finding |
|---|---------------|----|---------|
| 1 | Lab 2 Threagile model showed the app links as plain HTTP | Flows marked HTTPS and TLS | Removed in YAML only. No TLS test was run, so this is an evidence gap (`threat-register.md`) |
| 2 | Lab 2 model had a "Direct to App" link that skips the reverse proxy | Only F1 reaches App Service | The bypass path must be closed in the network, not just removed from the diagram |
| 3 | Earlier models had no pipeline, registry or Key Vault | TB-2, TB-3, TB-3a added with F2 to F5a | The supply chain is now in scope (T-02, T-03, T-04, T-07) |
| 4 | Earlier models had no payment provider | EXT boundary with F6 and F6b | Payment trust is now in scope (T-11, T-12) |
| 5 | All internet traffic was one flow with no detail | F1 carries 6 entry point threats from 5.3 | One arrow hid the /ftp, /metrics and admin exposure |

## Comparison with Juice Shop's own threat model

Juice Shop ships a Threat Dragon v1 model. Source: `evidence/lab5.1-juice-shop-model-compare.txt`.

| Item | Juice Shop model | This model (v2) |
|------|------------------|-----------------|
| Actors | Accounting, Admin, B2B and B2C customer browsers, Google | Internet user, Developer, Payment API |
| Processes | Angular front end, Application, B2B API | Actions workflow, App Service |
| Stores | Local File System, MarsDB, SQLite | Repository, Container registry, Key Vault, Azure SQL |
| Threats | 0 | 17 |
| Pipeline and deploy | Not modeled | Modeled (TB-2, TB-3a) |

The Juice Shop model splits users by role, which this model does not. That split would make the admin and accounting threats (T-10, I-5) easier to see, so role-based actors are a candidate for v3. The Juice Shop model has no threats and no build or deploy path, so it cannot show supply chain risk.
