# 07. CASMIQ: Roadmap

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (Workflow Studio's own status corrected to development preview; 1.1 recorded the owner decisions of December 25, 2026) |
| **Revision date** | December 29, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | Direction with classification. No dates or delivery commitments |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)). Workflow Studio status: platform main `0ad0f49`, see its [readiness record](../workflow-studio/06-READINESS-AND-VALIDATION.md) |
| **Evidence** | Recorded product decisions and present source lines |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [How to read this roadmap](#1-how-to-read-this-roadmap)
2. [Current position](#2-current-position)
3. [Roadmap overview](#3-roadmap-overview)
4. [Short-term development](#4-short-term-development)
5. [Medium-term development](#5-medium-term-development)
6. [Long-term direction](#6-long-term-direction)
7. [Technology evolution](#7-technology-evolution)
8. [Industry extensibility](#8-industry-extensibility)
9. [Release planning](#9-release-planning)
10. [Classification of all items](#10-classification-of-all-items)
11. [Dependencies and risks](#11-dependencies-and-risks)
12. [Open questions](#12-open-questions)

## 1. How to read this roadmap

There are **no dates**, because none have been approved. "Short", "medium" and "long" describe order and dependency. Items move only after the evidence of the earlier stage exists.

| Class | Meaning |
|---|---|
| **Approved** | The owner has decided the direction. This is not a delivery date or a contractual commitment |
| **Current** | Work exists on a source line or in preparation |
| **Proposed** | Recommended in this documentation, without approval |
| **Research** | The question is whether and how it can work |
| **Conceptual** | A possibility without a plan |

## 2. Current position

- A functional property sales application with 41 documented capabilities, 30 of them implemented on the main line.
- Two unmerged lines with self-service functions and the live assistant connection.
- A staging environment with synthetic data. A production qualification installation is in preparation. No customer production.
- Ecosystem technologies at different stages: MJETHRO-AI in development preview, JANE as an interface prototype in CASMIQ, Report Studio with an in-app foundation, Workflow Studio as a separate platform in development preview, not connected to CASMIQ.

## 3. Roadmap overview

```mermaid
flowchart TB
    subgraph S["Short term: consolidate and prove"]
        S1["One release line"]
        S2["Verified host and recovery"]
        S3["Live lead source"]
        S4["Controlled pilot"]
    end
    subgraph M["Medium term: assist and configure"]
        M1["JANE read-only,<br/>then confirmed changes"]
        M2["Workflow Studio pilot"]
        M3["Report Studio contract,<br/>AI-assisted reports"]
        M4["Query filters, AI analysis<br/>and recommendation"]
    end
    subgraph L["Long term: extend"]
        L1["Second industry"]
        L2["Independent products"]
        L3["Learned improvements<br/>from measured outcomes"]
    end
    S1 --> S2 --> S3 --> S4
    S4 --> M1 & M2 & M3 & M4
    M1 & M2 & M3 & M4 --> L1 --> L2
    M4 --> L3
```

## 4. Short-term development

**Goal:** a dependable product that a first organization can use under supervision.

| Item | Content | Class | Work package |
|---|---|---|---|
| Consolidation | Reconcile main, self-service and candidate lines, complete the CASMIQ name | Current | WP-01 |
| Complete test evidence | All suites on one revision and on the target database engine | Proposed gate | WP-01 |
| Production qualification | Separate installation, mail, monitoring, backup and restore drill | Current | WP-02 |
| Live provider verification | Test Page, permission review, ledger comparison | Current | WP-04 |
| Role workspaces | Staged rollout and conversion of older roles | Approved | WP-06 |
| Task corrections | Reschedule and reassign, complete on own page | Current in part | WP-06 |
| Record sharing screen, team removal | Close gaps between API and interface | Approved | WP-06 |
| Self-service entry | Hosted walk-through from demonstration to first lead | Current | WP-03 |
| Legal and privacy review | Notices, agreement, retention | Approved as a precondition | WP-05 |
| Controlled pilot | Baseline, supervised use, report | Proposed | WP-05 |

## 5. Medium-term development

**Goal:** intelligent and configurable operations on proven ground.

| Item | Content | Class | Work package |
|---|---|---|---|
| JANE read-only | Real engine, synthetic data, internal users, then a pilot | Current development, activation not approved | WP-07 |
| JANE confirmed changes | Tasks, viewing with transport, further forms | Proposed | WP-08 |
| Workflow Studio pilot | One process with waiting and human steps | Proposed | WP-09 |
| Report Studio | Stable dataset contract, scheduled delivery, server files | Approved direction, details proposed | WP-10 |
| AI-assisted reporting | Question to definition, labelled interpretation | Research | WP-10 |
| Matching foundation | Requirement profile, attribute search, project entity | Proposed | WP-11 |
| AI matching and recommendation | AI analyzes the filtered results and gives a presentable recommendation, measured against a rule-based baseline | Research | WP-11 |
| Custom roles | Roles for each organization within limits | Approved for later | WP-06 follow-up |
| Outbound messaging | Provider plugins with consent and human control | Approved for later | After WP-04 |
| Google services | Drive first, then mail and sheets | Approved for later | After WP-02 |
| Automated billing | After prices and terms | Approved for later | After WP-03 |
| Commission tracking | Separate optional module | Approved for later | After WP-05 |
| Shared provider gateway | One provider application for several installations | Approved, not built | WP-04 follow-up |

## 6. Long-term direction

**Goal:** a business operations technology that serves more than one industry.

| Item | Content | Class |
|---|---|---|
| Second industry solution | A real customer on the same business modules | Conceptual |
| Remote plugins and partner extensions | External code with granted capabilities | Approved for later, no design |
| Independent Report Studio | Reusable for other applications after a second consumer | Approved direction |
| Independent Workflow Studio | Processes across applications | Conceptual for CASMIQ |
| Learned ranking and forecasting | Only with outcomes and a baseline | Research |
| Proactive assistance | JANE points out changes within rules chosen by the user | Conceptual |
| Assistant for buyers | Skills suited to customers, with separate identity, privacy and safety design. JANE or a new agent: not decided | Conceptual, see Q1 |
| Multi-language interface | Beginning with the languages of the pilot | Proposed |

## 7. Technology evolution

```mermaid
flowchart TB
    subgraph Now
        N1["Rules on events"]
        N2["Reports as definitions"]
        N3["Scripted conversation"]
        N4["Recorded interests"]
        N5["Modules and bundled plugin"]
    end
    subgraph Next
        X1["Processes with state<br/>and human steps"]
        X2["Reports proposed<br/>from questions"]
        X3["Authorized live reading<br/>and proposals"]
        X4["Explainable matching"]
        X5["Stable dataset, event and<br/>capability contracts"]
    end
    subgraph Later
        L1["Processes across<br/>applications"]
        L2["Labelled interpretation<br/>and advice"]
        L3["Broader capabilities by<br/>measured reliability"]
        L4["Learned ranking"]
        L5["Independent products"]
    end
    N1 --> X1 --> L1
    N2 --> X2 --> L2
    N3 --> X3 --> L3
    N4 --> X4 --> L4
    N5 --> X5 --> L5
```

| Technology | Present | Evidence needed for the next stage | Not acceptable at any stage |
|---|---|---|---|
| **MJETHRO-AI and JANE** | Scripted, connection in development | Permission matrix, answer evaluation, cost and latency | Rights of its own, hidden actions, claims that a proposal is done |
| **Workflow Studio** | Not integrated | Contract, restart and repetition tests | Bypassing CASMIQ rules |
| **Report Studio and generative analytics** | In-app designer | Equality of generated and manual figures | AI as the source of a figure |
| **Intelligent matching** | Interests | Labelled examples, baseline | Unexplained ranking, protected characteristics |
| **Business intelligence** | Dashboards and drill-down | Confirmed definitions | Different definitions for one term |

## 8. Industry extensibility

A second industry is credible if the following can be answered with "yes": Do people make inquiries that one person must answer? Is there an appointment or inspection? Does a sale pass through stages? Are there internal decisions? Do managers need evidence?

| Example domain (illustration, not a plan) | Reused | New solution part |
|---|---|---|
| Vehicle sales | Leads, ownership, deals, approvals, reports | Vehicle, test drive, reservation |
| Education enrolment | Leads, tasks, requests, documents | Programme, intake period, orientation visit |
| Insurance advice | Contacts, deals, documents, privacy | Product, needs analysis, policy renewal |
| Building services | Leads, scheduling, transport pattern | Site, survey, quotation |

Regulated domains need their own legal analysis. Extension should begin with one real partner and not with a general template.

## 9. Release planning

### 9.1 Proposed release identification

Releases in this repository use the product prefix, for example `casmiq-v1.0.0`. **No CASMIQ release has been published here, and the version below is only an example of the naming rule.**

| Stage | Meaning | Data | Conditions |
|---|---|---|---|
| Development | A source line | Synthetic | Tests of the change |
| Evaluation | A fixed revision in staging | Synthetic | Known limitations listed |
| Release candidate | One frozen revision | Synthetic | Complete test evidence, upgrade rehearsal |
| Pilot | Supervised use | Real, after approval | [Conditions in document 06](06-READINESS-AND-VALIDATION.md#64-conditions-for-a-first-pilot-with-real-data) |
| General availability | Commercial offer | Real | Support, terms, prices, recovery proof |

### 9.2 Content of a release record

Version and date, revision, functions, database changes, compatibility, tests with environment, known limitations, security notes suitable for the public, evidence and rollback information. See [releases](releases/README.md).

## 10. Classification of all items

| Approved direction | Current activity | Proposed | Research | Conceptual |
|---|---|---|---|---|
| Real estate first on a general core | Consolidation of source lines | Phase order A to F | AI-assisted report composition | Second industry solution |
| One installation per customer | Production qualification | Controlled pilot plan | AI interpretation of figures | Assistant for buyers |
| CASMIQ as authority for ownership | Live provider preparation | Mandatory release gate | Quality of AI recommendations | Proactive assistance |
| Report Studio in the application first | Self-service entry | Workflow Studio pilot | Learned ranking and forecast | Processes across applications |
| Custom roles, commission module, outbound messaging, Google services, billing, remote plugins (all later) | JANE live connection with synthetic data | Confirmed changes by conversation, requirement profile, project entity, languages | Language quality in mixed Filipino and English | Independent commercial components |

## 11. Dependencies and risks

| Risk | Effect | Response |
|---|---|---|
| Source lines diverge further | Later consolidation becomes expensive | WP-01 before new breadth |
| Provider review takes long or is refused | No direct social media intake | Forms, import, connector |
| AI expectations exceed evidence | Loss of trust | Labels, evaluation before activation |
| One installation per customer limits growth | Operating effort | Automate provisioning, review Q16 at scale |
| Weak data in small organizations | Poor reports and matching | Simple capture, completeness display |
| Too many initiatives at once | Nothing is completed | Stage gates and one leading work package for each phase |
| Changing law or provider rules | Rework | Provider adapters, privacy functions, reviews |

## 12. Open questions

| # | Question |
|---|---|
| Q3 | Plans, prices and trial terms |
| Q4 | First second industry |
| Q21 | Approval of the recommended order |
| Q28 | Which roadmap items may be communicated to customers, and in what wording? |
| Q29 | When does a component receive its own release cycle? |

---

[CASMIQ documentation index](README.md) · Previous: [Readiness and validation](06-READINESS-AND-VALIDATION.md)
