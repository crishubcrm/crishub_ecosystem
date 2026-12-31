# Executive product summary

| | |
|---|---|
| **Company** | CrisHub Solutions Inc., Philippines |
| **Product** | CASMIQ |
| **Documentation date** | 31 December 2026 |
| **Source revision** | CASMIQ `main` `ff5b3f40` (29 December 2026) |
| **Stage** | Working staging MVP with sample data. Pre-revenue. No completed pilot |

## What CASMIQ is

CASMIQ is a sales CRM for real estate teams, first in the Philippines. An inquiry receives one owner, a response clock and a history. Agents follow up, book viewings, and move deals. Managers see workload and results. The public positioning used in the product documentation is: **Intelligent business operations, starting with real estate.**

The first users are independent agents, sales teams, brokerages and developer sales teams. Buyers do not use the application.

## What a reviewer can see today

- Public landing: [https://casmiq.uk](https://casmiq.uk)
- Sample-data demonstration: [https://staging.casmiq.uk/demo](https://staging.casmiq.uk/demo)
- Application sign-in hosts: [https://staging.casmiq.uk](https://staging.casmiq.uk) and [https://app.casmiq.uk](https://app.casmiq.uk)
- JANE controlled preview: [https://jane.casmiq.uk](https://jane.casmiq.uk) (credentials required; synthetic data)

On 31 December 2026 the landing page stated that the demo needs no account, uses made-up companies, and is read-only, and that free trials open soon.

## What is built

On current `main`, the core CRM is built and covered by automated tests: leads, contacts, deals, tasks, calendar, properties, viewings, transport, reservations, requests, documents, dashboards and in-app Report Studio. Role workspaces, audit and two-step sign-in for administrators are part of the application.

Facebook Lead Ads intake is built. A staging permission test on 27 December 2026 did not prove live lead-webhook delivery. This pack treats live Meta delivery as unverified.

## What is not the current product

| Item | Status |
|---|---|
| Paying customers or revenue | None claimed |
| Completed pilot | None. 2027 pilots in Cavite and Metro Manila are planned |
| JANE as a commercial CASMIQ feature | Not commercially deployed. Live broker exists on `main`, off by default. Separate preview site exists |
| MJETHRO-AI | Independent platform in development preview |
| Workflow Studio | Development preview. Not connected to CASMIQ |
| In-app Report Studio | Built inside CASMIQ |
| Separate Report Studio product | Later extraction target |
| Intelligent matching | Conceptual |

## Company and IP

CrisHub Solutions Inc. was incorporated in December 2026. Founder and President: Cristopher Magalang, with over 24 years of industry experience.

Founder-provided for this edition, and not reproduced as a filing in this public repository: Cristopher Magalang owns the original CASMIQ and licenses it non-exclusively to the company under Board Resolution BR-2026-008. CASMIQ IP is not described here as company-owned.

## Commercial direction

Working public masters state a pricing direction of ₱500 per user per month. Final packaging is not approved. Market-size figures in this repository are planning estimates and currently conflict with a later DICT figure set. See [TRACTION-AND-ROADMAP.md](TRACTION-AND-ROADMAP.md).
