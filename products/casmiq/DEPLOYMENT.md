# CASMIQ deployment and environments

| | |
|---|---|
| **Product** | CASMIQ |
| **Document version** | 1.2 |
| **Revision date** | 31 December 2026 |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) |
| **Live check** | Public URLs opened on 31 December 2026, without signing in |

This is a public overview. It omits host names, addresses, paths, environment values and provider identifiers.

## Installation model

Each customer company is intended to receive its own deployment and database. Code remains organization-aware. Shared multi-company hosting in one database is out of scope for the current design.

Installation models described in the source include a dedicated organization, a dedicated solo professional, and a future SaaS platform model. The SaaS platform install path was not available as a finished installer plan in the edition read here.

## Public addresses

| Address | Role observed on 31 December 2026 |
|---|---|
| [https://casmiq.uk](https://casmiq.uk) | Public landing. Sample-data figures. Demo requires no account. Free trials announced as opening soon |
| [https://www.casmiq.uk](https://www.casmiq.uk) | Redirects to `https://casmiq.uk` |
| [https://staging.casmiq.uk](https://staging.casmiq.uk) | Application host used for staging and the public demo. Sign-in, demo, legal pages and `/guide` answered |
| [https://app.casmiq.uk](https://app.casmiq.uk) | Application host. Sign-in and legal pages answered. Product notes also name this address for a production-style installation |
| [https://jane.casmiq.uk](https://jane.casmiq.uk) | Controlled preview of JANE. Not a CASMIQ customer deployment |

Product documents of 26 December 2026 describe `casmiq.uk` as the landing site, `staging.casmiq.uk` as UAT, and `app.casmiq.uk` as production. This public documentation does **not** treat CASMIQ as commercially launched: there is no recorded paying customer, and legal APIs on 31 December 2026 still reported `counsel_reviewed: false`.

Health endpoints on that date: staging reported `ok`. The `app.casmiq.uk` health endpoint reported `degraded`. That is an operational observation, not a customer-availability claim.

## What a release does, at a high level

A release is prepared from a chosen commit, checked, backed up, migrated, verified, and can be rolled back. Browser setup can finish a new installation. Demonstration data is synthetic and is refused outside non-production profiles.

Restore on the target host remains a gate before real customer data. This edition did not re-run a host restore drill.

## Environments and data

| Stage | Meaning in this documentation |
|---|---|
| Local / test | Disposable databases and synthetic data |
| Staging demonstration | Public sample companies, read-only demo, optional sandbox |
| Controlled preview | JANE preview with synthetic data and issued credentials |
| Controlled pilot | Planned. Not started. Real data only after the published gates |
| Commercial production | Not claimed. Pre-revenue. No pilot completed |

## Integrations in a deployment

Meta Lead Ads, Messenger, WhatsApp and Google Calendar exist in code. Several remain in test or evaluation mode. Customer email and message replies stay off unless a deployment switches them on. Outside calls run from server jobs, not from a page load.

## Related

- [Readiness](06-READINESS-AND-VALIDATION.md)
- [Developer guide](DEVELOPER-GUIDE.md)
- [Reviewer quick-start](../../startup-submission/evaluator-pack/REVIEWER-QUICK-START.md)
