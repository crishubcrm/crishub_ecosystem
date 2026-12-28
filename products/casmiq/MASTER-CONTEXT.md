# CASMIQ: Master context

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (Workflow Studio's own status corrected to development preview; 1.1 recorded the owner decisions of December 25, 2026) |
| **Revision date** | December 29, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | Functional prototype and MVP, pre-revenue, staging with synthetic data |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)). Workflow Studio status: platform main `0ad0f49`, see its [readiness record](../workflow-studio/06-READINESS-AND-VALIDATION.md) |
| **Evidence** | The seven primary documents |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) |
| **Open questions** | Section 19 |

This document gives writers, engineers, reviewers and AI assistants the consolidated context of CASMIQ. **The seven primary documents remain authoritative.** If this summary and a primary document disagree, the primary document is right and this file must be corrected.

## 1. Product background

CASMIQ began as an application for property sales teams that lost inquiries between social media, chat and spreadsheets. It grew into a modular operations application: inquiry capture, accountable ownership, follow-up, viewings with transport, holds, deals, internal requests, documents, rules and reports. It was renamed CASMIQ in December 2026. It is developed by CrisHub, together with separate technology initiatives for AI, workflows and reporting.

## 2. Product identity

- **Name:** CASMIQ, always in capitals.
- **Positioning:** **Intelligent business operations, starting with real estate.**
- **Definition:** a business operations application in which every customer inquiry has one accountable owner, every step leaves a governed record, and assistance acts only through the permissions and rules that bind a person.
- **Two statements that must stay separate:** (1) a working application exists. (2) A broader technology vision exists, partly prototyped, planned or conceptual.
- **Do not reduce it** to "another real estate CRM", and do not inflate it to "a deployed AI platform".

Details: [01](01-PURPOSE-AND-VISION.md#1-product-identity).

## 3. Strategic direction

Consolidate one release, prove it with a controlled pilot, add permission-bound conversation, add configurable processes and analytics, then test reuse in a second industry. Details: [07](07-ROADMAP.md).

## 4. Product philosophy

One accountable owner. Nothing disappears silently. Facts are derived. People keep consequential decisions. Complete without AI. Assistance has no authority of its own. One model for one agent or a company. General first, industry second.

## 5. Target users

Agents (including independent agents), team leaders, sales managers, brokers and owners, directors, operations coordinators and managers, site administrators and privacy officers. The first market is property sales organizations in the Philippines. Buyers do not use the application.

## 6. Domain concepts

| Term | Meaning |
|---|---|
| **Contact** | A person or organization |
| **Lead** | One inquiry of a contact |
| **Holder** | The person or pool responsible for a record |
| **Pool** | A shared place from which eligible people claim |
| **Handover** | An offer of responsibility. It moves on acceptance |
| **Attention** | A derived level with reasons |
| **Neglected** | An open lead without customer contact longer than the interval |
| **Workable** | Open, held by a person, with phone or email |
| **Deal** | A sales opportunity with a stage and an outcome |
| **Viewing or tripping** | A visit to a property |
| **Hold or reservation** | A limited exclusive option on a property |
| **Interest** | A recorded preference of a contact for a property |
| **Request** | A typed internal need with decisions and fulfilment |
| **Workspace** | A presentation for a kind of work, without rights |
| **Data scope** | Which records a permission reaches |
| **Capability** | A described operation with permission and risk class |
| **Delegated grant** | A short-lived right of an assistant to read for one person |

## 7. Core capabilities

| Group | IDs | State in brief |
|---|---|---|
| Foundation | CAS-IDN-01, CAS-ORG-01, CAS-ACC-01, CAS-WSP-01 | Implemented |
| Customers | CAS-CNT-01 | Implemented |
| Leads | CAS-LEA-01 to 06 | Implemented. Live provider proof missing (05). Project attribution unmerged (06) |
| Engagement | CAS-ENG-01 to 04 | Implemented. Messaging needs live verification (04) |
| Sales | CAS-DEA-01, 02 | Implemented |
| Real estate | CAS-REA-01 to 04 | Implemented |
| Workflow | CAS-REQ-01, CAS-WFL-01, 02 | Requests and rules implemented. Workflow Studio integration planned (WFL-02) |
| Reporting | CAS-RPT-01 to 04 | Implemented in the application. Product and AI analytics planned (04) |
| AI assistance | CAS-AIA-01 to 04 | Interface prototype (01), live connection in development (02), summary prototype (03), confirmed changes in development (04) |
| Matching | CAS-MAT-01, 02 | Interests implemented (01). Matching conceptual (02) |
| Documents and data | CAS-DOC-01, CAS-DAT-01 | Implemented |
| Platform | CAS-PLT-01 to 05 | Implemented. Self-service access unmerged (05) |

Specifications: [02](02-DESIGN-AND-SPECIFICATIONS.md#3-capability-specifications).

## 8. Product functionality in one paragraph

An inquiry arrives by form, connector, import or hand. CASMIQ verifies it, finds the person, creates one lead and assigns one holder. The holder sees it in My Day, contacts the customer, records the result and qualifies the need. A viewing is planned with property, calendar and transport. A deal follows with stages and an optional hold. Internal requests and approvals run beside it. Managers see workload, neglect, response and results, and open the records behind each figure. Every important change is audited.

## 9. Existing and proposed innovations

| Mechanism | State |
|---|---|
| Responsibility as recorded transitions | Implemented |
| Synchronization ledger that holds and does not drop | Implemented, live proof missing |
| One derived attention model | Implemented |
| Versioned rules with narrow, allow-listed power | Implemented |
| Live reports recalculated for each viewer | Implemented |
| Capability catalog for people, systems and assistants | Implemented as a contract |
| Reply that references records and does not retell them | Prototype |
| Delegated identity bounded by live permissions | In development |
| Generated reports over authoritative figures | Planned |
| Explainable matching | Conceptual |

## 10. Architecture overview

A modular monolith: platform services, business modules, integrations and a real estate solution, with enforced dependency direction. A browser application uses a versioned API. Business change, audit and event are written in one transaction, and side effects follow. One installation and one database for each customer organization, with organization-aware code. Details: [03](03-ARCHITECTURE-AND-TECHNOLOGY.md#2-system-architecture).

## 11. Technology stack

PHP 8.2 or later with Laravel 12. TypeScript with React 18, React Router and Vite. CrisGen UI (CrisHub). MariaDB 11.8 in staging, MySQL 8.4 in reference tests. OpenAPI and JSON Schema contracts. PHPUnit, Vitest and Playwright. No separate broker or service is required.

## 12. Related technologies and integrations

| Technology | Identity | State with CASMIQ |
|---|---|---|
| **MJETHRO-AI** | Reusable AI engine behind the scenes | Integration in development, contract version 1, simulated on both sides. See its [master context](../mjethro-ai/MASTER-CONTEXT.md) |
| **JANE** | The communicating agent that people talk to in CASMIQ | Prototype with scripted replies |
| **Workflow Studio** | Configurable processes | Separate platform in development preview. Integration planned, not connected. Not the same as built-in rules |
| **Report Studio** | Configurable analytics | In-app foundation, product planned |
| **Intelligent matching** | Query filters from the need, AI analysis of the results, presentable recommendation | Conceptual, ownership open |
| **Meta Lead Ads, Messenger, WhatsApp** | Lead and message channels | Built, tested with a simulation |
| **Google Calendar** | One-way copy | Test mode |

## 13. Business rules to remember

One holder. Responsibility moves on acceptance. Lateness never changes the owner. Only customer contact counts as contact. No automatic merge. No self-approval, except where an explicit policy lets a solo owner act directly. Rules never message customers, change owners or delete. One open hold per property. Reports and assistants never exceed the viewer's rights. Complete list: [02, section 6.2](02-DESIGN-AND-SPECIFICATIONS.md#62-central-business-rules).

## 14. Design decisions

Fourteen architecture decisions with context, alternatives and trade-offs: [03, section 11](03-ARCHITECTURE-AND-TECHNOLOGY.md#11-architecture-decisions). Implementation decisions: [05, section 6](05-IMPLEMENTATION-PLAN.md#6-implementation-decisions).

## 15. Current implementation status

Functional prototype and MVP. Pre-revenue. Staging with synthetic data. No production customer. Three source lines, see [source revisions](README.md#source-revisions). 41 capabilities: 30 implemented, 4 in development, 2 requiring verification, 2 prototypes, 2 planned, 1 conceptual. Evidence: [06](06-READINESS-AND-VALIDATION.md).

## 16. Development priorities

1. One release line with complete test evidence.
2. Verified host, including restore.
3. Live lead source.
4. Controlled pilot with a baseline.
5. Read-only JANE with synthetic data in parallel, without delaying 1 to 4.

This order is recommended and not approved.

## 17. Roadmap summary

Short term: consolidate and prove. Medium term: assist and configure. Long term: extend to other industries and independent components. No dates.

## 18. Known limitations

- No live provider delivery, no AI model in use and no customer result has been recorded.
- No property search by attributes, no project entity, no structured requirement profile.
- No visual process designer, scheduled report, server-made PDF or cross-dataset report.
- No custom roles, automated billing, commission or accounting.
- Provisioning needs an operator. Restore on the target host is not proven.
- Interface in English only.

## 19. Open product questions

The most important: agent for a possible customer-facing assistant (Q1), owner of matching (Q2), plans and prices (Q3), scope of the first release (Q20), pilot and baseline (Q25), response target and conversion definition (Q6, Q7), AI provider and data position (Q13). Each primary document lists its own questions. The numbers are unique in the set.

## 20. Primary documents

1. [Purpose and vision](01-PURPOSE-AND-VISION.md)
2. [Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md)
3. [Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md)
4. [Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md)
5. [Implementation plan](05-IMPLEMENTATION-PLAN.md)
6. [Readiness and validation](06-READINESS-AND-VALIDATION.md)
7. [Roadmap](07-ROADMAP.md)

---

[CASMIQ documentation index](README.md)
