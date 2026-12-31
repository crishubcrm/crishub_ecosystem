# 02. CASMIQ: Design and specifications

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (source and live-check update of 31 December 2026) |
| **Revision date** | 31 December 2026 |
| **Documentation status** | Updated edition, for review by the product owner |
| **Implementation status** | 33 of 41 capabilities implemented on `main`. None in customer production |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) ([explanation](README.md#source-revision)) |
| **Evidence** | Source code, API contract, capability catalog, module manifests and automated tests |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [How to read this specification](#1-how-to-read-this-specification)
2. [Capability catalog](#2-capability-catalog)
3. [Capability specifications](#3-capability-specifications)
4. [Non-functional specifications](#4-non-functional-specifications)
5. [Product and experience design](#5-product-and-experience-design)
6. [Business rules and domain models](#6-business-rules-and-domain-models)
7. [Practical use cases](#7-practical-use-cases)
8. [Acceptance scenarios that apply to every capability](#8-acceptance-scenarios-that-apply-to-every-capability)
9. [Open questions](#9-open-questions)

## 1. How to read this specification

Each major capability has a stable identifier such as `CAS-LEA-03`. The identifier does not change when a capability is renamed or moves between documents. The same identifiers are used in the [flows](04-PROCESS-AND-DESIGN-FLOWS.md), the [implementation plan](05-IMPLEMENTATION-PLAN.md), the [readiness matrix](06-READINESS-AND-VALIDATION.md) and the [roadmap](07-ROADMAP.md).

**Status vocabulary**

| Status | Meaning |
|---|---|
| **Implemented** | The function exists on the main source line with automated tests. It does not mean "in production": CASMIQ has no production installation |
| **Prototype** | It runs and can be demonstrated, with simulated or restricted behaviour |
| **In development** | Code exists on a source line that has not been merged into main |
| **Planned** | A direction that the owner has stated, without an implementation |
| **Conceptual** | An idea with a proposed design and no commitment |
| **Requires verification** | Code and tests exist, but correct operation depends on an outside party or environment that has not been tested |

**Source line.** This edition reads one `main` revision. The 25 December edition used three lines; those lines are now merged. See [source revision](README.md#source-revision).

Statements that begin with "Proposed:" describe a design that does not exist in code.

## 2. Capability catalog

| ID | Capability | Status | Source line | Domain |
|---|---|---|---|---|
| [CAS-IDN-01](#cas-idn-01) | Identity and session assurance | **Implemented** | Main line | Reusable |
| [CAS-ORG-01](#cas-org-01) | Organization, teams and hierarchy | **Implemented** | Main line | Reusable |
| [CAS-ACC-01](#cas-acc-01) | Roles, permissions and data scope | **Implemented** | Main line | Reusable |
| [CAS-WSP-01](#cas-wsp-01) | Role workspaces and daily work | **Implemented** | Main line | Reusable |
| [CAS-CNT-01](#cas-cnt-01) | Contacts, companies and customer history | **Implemented** | Main line | Reusable |
| [CAS-LEA-01](#cas-lea-01) | Lead capture and intake | **Implemented** | Main line | Reusable |
| [CAS-LEA-02](#cas-lea-02) | Qualification, status and attention | **Implemented** | Main line | Reusable |
| [CAS-LEA-03](#cas-lea-03) | Ownership, claims and handover | **Implemented** | Main line | Reusable |
| [CAS-LEA-04](#cas-lea-04) | Lead routing | **Implemented** | Main line | Reusable |
| [CAS-LEA-05](#cas-lea-05) | Meta Lead Ads connection and synchronization ledger | **Requires verification** | Main line | Reusable |
| [CAS-LEA-06](#cas-lea-06) | Multi-source inquiries and project attribution | **Implemented** | Main line | Reusable |
| [CAS-ENG-01](#cas-eng-01) | Activities and timeline | **Implemented** | Main line | Reusable |
| [CAS-ENG-02](#cas-eng-02) | Tasks, follow-up and escalation | **Implemented** | Main line | Reusable |
| [CAS-ENG-03](#cas-eng-03) | Calendar and scheduling view | **Implemented** | Main line | Reusable |
| [CAS-ENG-04](#cas-eng-04) | Messaging channels | **Requires verification** | Main line | Reusable |
| [CAS-DEA-01](#cas-dea-01) | Deals and pipeline | **Implemented** | Main line | Reusable |
| [CAS-DEA-02](#cas-dea-02) | Forecast and goals | **Implemented** | Main line | Reusable |
| [CAS-REA-01](#cas-rea-01) | Property records | **Implemented** | Main line | Real estate |
| [CAS-REA-02](#cas-rea-02) | Property viewings (trippings) | **Implemented** | Main line | Real estate |
| [CAS-REA-03](#cas-rea-03) | Reservations (holds) | **Implemented** | Main line | Real estate |
| [CAS-REA-04](#cas-rea-04) | Transport for viewings | **Implemented** | Main line | Real estate |
| [CAS-REQ-01](#cas-req-01) | Requests and approvals | **Implemented** | Main line | Reusable |
| [CAS-WFL-01](#cas-wfl-01) | Rule-based automation and business rules | **Implemented** | Main line | Reusable |
| [CAS-WFL-02](#cas-wfl-02) | Workflow Studio integration | **Planned** | No code | Reusable |
| [CAS-RPT-01](#cas-rpt-01) | Operational dashboards and reports | **Implemented** | Main line | Reusable |
| [CAS-RPT-02](#cas-rpt-02) | In-app Report Studio | **Implemented** | Main line | Reusable |
| [CAS-RPT-03](#cas-rpt-03) | My Reports and prompt-to-template | **Implemented** | Main line | Reusable |
| [CAS-RPT-04](#cas-rpt-04) | Report Studio product and generative analytics | **Planned** | No code | Reusable |
| [CAS-AIA-01](#cas-aia-01) | JANE conversation interface | **Prototype** | Main line | Reusable |
| [CAS-AIA-02](#cas-aia-02) | JANE live connection and delegated identity | **Requires verification** | Main line, off by default | Reusable |
| [CAS-AIA-03](#cas-aia-03) | Relationship summary pilot | **Prototype** | Main line | Reusable |
| [CAS-AIA-04](#cas-aia-04) | Conversational operations with confirmation | **Implemented** | Main line | Reusable |
| [CAS-MAT-01](#cas-mat-01) | Interest and requirement foundation | **Implemented** | Main line | Real estate |
| [CAS-MAT-02](#cas-mat-02) | Intelligent matching | **Conceptual** | No code | Mixed |
| [CAS-DOC-01](#cas-doc-01) | Documents and templates | **Implemented** | Main line | Reusable |
| [CAS-DAT-01](#cas-dat-01) | Import, export and saved views | **Implemented** | Main line | Reusable |
| [CAS-PLT-01](#cas-plt-01) | Module system, plugins and configuration | **Implemented** | Main line | Reusable |
| [CAS-PLT-02](#cas-plt-02) | API, events, webhooks and capability catalog | **Implemented** | Main line | Reusable |
| [CAS-PLT-03](#cas-plt-03) | Audit, privacy and retention | **Implemented** | Main line | Reusable |
| [CAS-PLT-04](#cas-plt-04) | Provisioning, subscription and operations | **Implemented** | Main line | Reusable |
| [CAS-PLT-05](#cas-plt-05) | Self-service access and public demonstration | **Implemented** | Main line | Reusable |

**Totals:** 41 capabilities. 33 implemented, 3 requires verification, 2 planned, 2 prototype, 1 conceptual.

```mermaid
flowchart TB
    subgraph Assist["Assistance"]
        AIA["CAS-AIA<br/>JANE, summaries"]
        MAT["CAS-MAT<br/>matching"]
    end
    subgraph Insight["Insight and configuration"]
        RPT["CAS-RPT<br/>reports, Report Studio"]
        WFL["CAS-WFL, CAS-REQ<br/>rules, requests, approvals"]
    end
    subgraph Sales["Sales operations"]
        LEA["CAS-LEA<br/>inquiries, ownership, routing"]
        ENG["CAS-ENG<br/>activity, tasks, calendar, messages"]
        DEA["CAS-DEA<br/>deals, forecast"]
        CNT["CAS-CNT<br/>customers"]
    end
    subgraph RE["Real estate solution"]
        REA["CAS-REA<br/>properties, viewings, holds, transport"]
    end
    subgraph Found["Foundation and platform"]
        F1["CAS-IDN, CAS-ORG, CAS-ACC, CAS-WSP"]
        F2["CAS-PLT, CAS-DOC, CAS-DAT"]
    end
    Assist --> Insight --> Sales
    Assist --> Sales
    REA --> Sales
    Sales --> Found
    Insight --> Found
```

## 3. Capability specifications

### 3.1 Foundation: identity, organization, access and workspace

<a id="cas-idn-01"></a>

#### CAS-IDN-01: Identity and session assurance

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Establish who a person is and how strongly that has been proven, before any business data is shown. |
| **Actors** | Every user, site administrator. |
| **Functional behaviour** | Password sign-in with server-side sessions, password recovery and set-up links, time-based second factor with recovery codes, sign-out, and a change of password that ends other sessions. Accounts can be invited or requested and approved. |
| **Inputs** | Email, password, one-time code, set-up link. |
| **Outputs** | An authenticated session, or a clear refusal that does not reveal whether an account exists. |
| **Preconditions** | The person has an active membership in the organization of this installation. |
| **Business rules** | Administrative roles require a second factor. Sensitive actions require a session of sufficient assurance. A suspended or removed member cannot enter. |
| **Processing** | Credentials are checked, attempts are limited, the session is regenerated, the organization context is resolved, and any outstanding enrolment is enforced before other requests proceed. |
| **Data** | User, membership, session, second-factor enrolment, recovery codes (stored only as hashes), audit entries. |
| **Constraints** | Browser clients use the session. Bearer tokens for machines are a separate module that is off by default. |
| **Dependencies** | Email delivery, audit, organization context. |
| **Permissions** | None to sign in. User administration requires administrative permission. |
| **Error conditions** | Wrong credentials, too many attempts, expired link, missing second factor, suspended member. |
| **Alternative scenarios** | Lost second factor: a recovery code, or a reset by an administrator that is audited. An administrator can issue a set-up link when mail is unavailable. |
| **Acceptance criteria** | A person without an active membership never reaches business data. An administrator without a second factor is stopped at enrolment. Every sign-in, failure and reset is auditable. |

<a id="cas-org-01"></a>

#### CAS-ORG-01: Organization, teams and hierarchy

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Represent any customer, from one agent to a company with several levels, with one model. |
| **Actors** | Owner, site administrator, managers. |
| **Functional behaviour** | One organization per installation, a tree of units (departments, divisions, teams), memberships with leader and manager assignments, temporary assignments with an end date, and absences with a delegate. |
| **Inputs** | Unit names and parents, members, assignment dates, absence dates and delegate. |
| **Outputs** | The reporting structure that drives data scope, routing, approvals and reports. |
| **Preconditions** | An organization exists. The installation is set up. |
| **Business rules** | Units form a tree of limited depth without cycles. A solo customer has one organization, one default team and one owner. No separate model exists for individuals. A temporary assignment must end in the future. |
| **Processing** | Changes are versioned. A change of structure changes data scope at the next request, because scope is computed and not copied. |
| **Data** | Organization, unit, membership, unit assignment, absence. |
| **Constraints** | One organization per installation by architectural decision, although the code is organization-aware throughout. |
| **Dependencies** | Identity, audit. |
| **Permissions** | Organization administration. Managers see the units that they manage. |
| **Error conditions** | Circular parent, invalid dates, removal of the last administrator, stale version. |
| **Alternative scenarios** | A member leaves: open work is listed and transferred before or after removal and is not lost. |
| **Acceptance criteria** | The same screens and permissions serve one person and many teams. Moving a person between teams changes what they can see without a data migration. |

<a id="cas-acc-01"></a>

#### CAS-ACC-01: Roles, permissions and data scope

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Decide what a person may do and which records that permission reaches, in one place, for every channel. |
| **Actors** | Site administrator, all users indirectly. |
| **Functional behaviour** | Permissions are granted through roles. A person may hold several active roles with start and end dates. The result is their union. A separate data scope decides reach: own records, the hierarchy below, or the organization. Records can be shared explicitly and work can be delegated for a time. |
| **Inputs** | Role assignments, dates, unit assignments, shares, delegations. |
| **Outputs** | An authorization decision for every request, list, count, export, report and assistant read. |
| **Preconditions** | Active membership. |
| **Business rules** | Nobody assigns roles to themselves. Technical administration does not include business records. Some permissions can be used only by a person in a session and never by a token or an assistant. Hidden and missing records answer alike. |
| **Processing** | The server resolves active roles, computes the scope and applies it inside the query, so totals and lists agree. The screen hides what is not permitted, but that is never the control. |
| **Data** | Role catalogue, role assignment, share, delegation, audit. |
| **Constraints** | Organization-specific custom roles are planned, not built. Record shares exist in the API without a dedicated screen. |
| **Dependencies** | CAS-ORG-01, CAS-IDN-01. |
| **Permissions** | Role administration. |
| **Error conditions** | Forbidden operation, attempt to raise one's own access, expired assignment. |
| **Alternative scenarios** | Acting manager: a time-limited delegation instead of a shared password. |
| **Acceptance criteria** | A person outside the scope cannot infer a record from a list, a count, a search result, a report or an error message. |

<a id="cas-wsp-01"></a>

#### CAS-WSP-01: Role workspaces and daily work

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Start each person where their work is. |
| **Actors** | All users. |
| **Functional behaviour** | Four workspaces (Sales, Operations, Management, Site administration) with their own landing page, navigation, default lists and notification filter. My Day shows what needs action, sales progress and today's schedule. The team view shows workload, neglected leads and response. A launchpad and quick actions give short paths. A right-hand panel carries page guidance, help and the assistant. |
| **Inputs** | The person's roles, their chosen workspace, live work data. |
| **Outputs** | A prioritized list of work and an entry to each record. |
| **Preconditions** | At least one role that opens a workspace. |
| **Business rules** | A workspace changes presentation and never permission. The server checks the chosen workspace on every request. |
| **Processing** | Attention and due items are derived when the page is read. Each browser tab keeps its own workspace. |
| **Data** | Workspace preference, notification, derived attention. |
| **Constraints** | Rollout to every role is staged. Older combined roles may see a combined navigation. |
| **Dependencies** | CAS-ACC-01, CAS-LEA-02, CAS-ENG-02. |
| **Permissions** | Permission to enter the workspace. |
| **Error conditions** | A workspace that is no longer permitted answers a conflict and the tab recovers. |
| **Alternative scenarios** | On a phone the same work is reached through a bottom bar, and lists become compact rows with call and message actions. |
| **Acceptance criteria** | An agent sees overdue work first. Switching workspace never reveals a record that the person could not already open. |

### 3.2 Customer records

<a id="cas-cnt-01"></a>

#### CAS-CNT-01: Contacts, companies and customer history

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Keep one understandable record of a person or company across every inquiry and channel. |
| **Actors** | Agents, managers, operations, privacy officer. |
| **Functional behaviour** | Create, search and edit contacts and companies, keep contact methods, preferences and consent, see open deals, inquiries, leads, viewings, documents and interests, and read one timeline of everything that happened. |
| **Inputs** | Name, phone, email, town, company, preferences, consent, notes. |
| **Outputs** | A customer page with a timeline, possible duplicates and related records. |
| **Preconditions** | Permission to view contacts in scope. |
| **Business rules** | Possible duplicates are shown with the reason and are never merged automatically. A merge is an authorized, audited action. Phone numbers are normalized. Timeline entries from records that the viewer may not see are left out. |
| **Processing** | Matching on normalized phone and email at intake and at entry. The timeline is assembled from the owning modules through a common contract. |
| **Data** | Contact, company, contact method, consent, activity, tag. |
| **Constraints** | Duplicate detection is by exact normalized values, not fuzzy or learned. |
| **Dependencies** | CAS-ENG-01, CAS-PLT-03. |
| **Permissions** | View, create, update and manage contacts. Merge needs management permission. |
| **Error conditions** | Invalid phone, stale version, merge conflict, forbidden contact. |
| **Alternative scenarios** | Two people share a phone: both records remain and the hint explains why. An organization is the customer: a company record is linked. |
| **Acceptance criteria** | Every inquiry of a customer that the viewer may see is reachable from one page. No merge happens without a person. |

### 3.3 Lead management

<a id="cas-lea-01"></a>

#### CAS-LEA-01: Lead capture and intake

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Bring every inquiry into one queue with its source, once. |
| **Actors** | Agents, operations, external systems. |
| **Functional behaviour** | Manual entry, spreadsheet import with preview, hosted website forms, a signed inbound connector for other systems, and provider integrations. Each path uses the same intake service. |
| **Inputs** | Person, contact method, source (walk-in, phone, website, referral, social media, event, other), message, project, received time, external reference. |
| **Outputs** | A lead with a contact, a first holder, a timeline entry and an event. |
| **Preconditions** | The module and the source are enabled. At least one identifying value is present. |
| **Business rules** | An external reference can create only one lead. Late delivery is recognized from the source time. An inquiry that arrives while the subscription is suspended is held and not dropped. |
| **Processing** | Validate, normalize, find or create the contact, create the lead, route or pool it, write audit and event in one transaction, then create the first-response task and notify. |
| **Data** | Lead, contact, source reference, intake record. |
| **Constraints** | Imports are limited in rows per file. Website forms are off by default. |
| **Dependencies** | CAS-CNT-01, CAS-LEA-04, CAS-PLT-02. |
| **Permissions** | Create leads, import, or a registered connector source. |
| **Error conditions** | Missing contact method, malformed file, invalid signature, replayed delivery, unknown source. |
| **Alternative scenarios** | The same delivery arrives twice: the first result is returned and no second lead is made. Several matches: a new contact is made and possible duplicates are shown. |
| **Acceptance criteria** | One inquiry creates one lead whatever the number of deliveries. Every lead has a source and a holder or pool. |

<a id="cas-lea-02"></a>

#### CAS-LEA-02: Qualification, status and attention

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Show the state of each inquiry and whether it needs action now, for a stated reason. |
| **Actors** | Agents, team leaders, managers. |
| **Functional behaviour** | Status moves through new, contacted and qualified to converted or disqualified. Qualification facts cover budget, timeline, financing and area. The attention model marks each open lead as act, watch or ok with reasons such as no owner, in a pool, overdue task, never contacted, no recent contact or arrived late from the source. |
| **Inputs** | Status, reason, qualification facts, activities, tasks, clock. |
| **Outputs** | Status history, attention level and reasons, list tabs (new, contacted, qualified, workable, neglected, unassigned, closed), first-response time. |
| **Preconditions** | The lead is in scope. |
| **Business rules** | Converted is final. Disqualification needs a reason. Reopening is a management action. Only customer contact resets the clock: a note or a status change does not. A lead is workable when it is open, held by a person and has a phone or email. |
| **Processing** | Attention is computed when it is read and never stored. The same rule feeds lists, My Day, the team view and reports. |
| **Data** | Lead, status history, qualification, activity, task. |
| **Constraints** | The neglect interval is a configurable default. The company-specific response target is an open decision. |
| **Dependencies** | CAS-ENG-01, CAS-ENG-02. |
| **Permissions** | Update leads in scope. The holder or an authorized manager works the lead. |
| **Error conditions** | Invalid transition, missing reason, stale version, not the holder. |
| **Alternative scenarios** | The customer returns after disqualification: a manager reopens the lead, or a new inquiry is linked to the same contact. |
| **Acceptance criteria** | Two screens never disagree about whether a lead is neglected. Every reason can be explained from recorded facts. |

<a id="cas-lea-03"></a>

#### CAS-LEA-03: Ownership, claims and handover

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Keep exactly one accountable holder for every record that can be assigned. |
| **Actors** | Agents, team leaders, managers, operations coordinator. |
| **Functional behaviour** | Claim from a pool, offer a handover, accept, decline or withdraw, release to a pool, reassign, transfer between teams, and review conflicts. The full responsibility history is shown. |
| **Inputs** | Record, target person or pool, reason, version. |
| **Outputs** | A new holder, a history entry, notifications, an audit entry. |
| **Preconditions** | The record is open and in scope. The receiver is eligible and present. |
| **Business rules** | One holder at a time, person or pool. The first claim wins. **A handover does not move responsibility until it is accepted.** Offers do not expire silently: the receiver is reminded. Overdue work never removes ownership automatically. Leads belong to a team, and moving a lead to another team needs its own permission. |
| **Processing** | The assignment row is locked, eligibility is checked, the holder changes, and history, audit and event are written in the same transaction. |
| **Data** | Assignment, handover, pool, history. |
| **Constraints** | Industry-neutral: the same module can assign any registered record type. |
| **Dependencies** | CAS-ORG-01, CAS-ACC-01. |
| **Permissions** | Claim, offer, accept, reassign, release and transfer are separate permissions. |
| **Error conditions** | Already claimed, receiver not eligible, offer already answered, stale version, forbidden transfer. |
| **Alternative scenarios** | Two agents claim at once: one receives the lead and the other receives a clear conflict. The receiver is absent: the delegate is offered the work. |
| **Acceptance criteria** | Under concurrent claims exactly one succeeds. At any past moment the holder can be determined from history. |

<a id="cas-lea-04"></a>

#### CAS-LEA-04: Lead routing

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Choose the first holder of a new lead by rules that a manager can read and test. |
| **Actors** | Operations coordinator, manager. |
| **Functional behaviour** | Ordered rules with conditions on source, form, project and similar facts, and a target: a person, a pool, round robin or the member with the fewest open leads. A dry run shows what a rule would decide. |
| **Inputs** | Rule order, conditions, target, caps, fallback. |
| **Outputs** | A holder with the rule that chose them. |
| **Preconditions** | A rule is enabled. New rules start disabled. |
| **Business rules** | The first matching rule decides. Absent and capped members are skipped. Rules for a team's lead source choose only people of that team. Without a match the lead goes to a pool. |
| **Processing** | Evaluated inside intake. The rotation cursor is locked so that concurrent leads are distributed correctly. |
| **Data** | Routing rule, cursor, decision record. |
| **Constraints** | Deterministic rules only. There is no scoring or learning. |
| **Dependencies** | CAS-LEA-01, CAS-LEA-03, CAS-ORG-01. |
| **Permissions** | Manage routing. |
| **Error conditions** | No eligible person, invalid condition, stale version. |
| **Alternative scenarios** | Everyone is absent or at the cap: the fallback pool receives the lead and it shows as unassigned. |
| **Acceptance criteria** | The dry run and the real decision agree for the same facts. No lead is left without a holder or pool. |

<a id="cas-lea-05"></a>

#### CAS-LEA-05: Meta Lead Ads connection and synchronization ledger

**Status:** Requires verification (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Receive inquiries from Facebook and Instagram lead forms without silent loss. |
| **Actors** | Operations coordinator, administrator, agent with an own Page. |
| **Functional behaviour** | A guided connection for Pages, choice of forms, field mapping, Page-to-team routing, signed event intake, periodic reconciliation, health checks, and a ledger screen that shows each item and its state. |
| **Inputs** | Page authorization by a person who controls the Page, form selection, field mapping, provider events. |
| **Outputs** | Imported leads with source references, held and duplicate items, connection health. |
| **Preconditions** | The provider application is configured, the module is enabled and a Page is connected. |
| **Business rules** | Items are queued, held, imported, duplicate, excluded, erased or discarded, always with a reason. A paused form holds and does not drop. CASMIQ is the authority for ownership: provider forms carry no agent identifiers. Each agent connects with their own login. |
| **Processing** | Verify the signature, store the event, fetch the lead, map fields, pass to intake, record the result. A scheduled reconciliation asks the provider for anything that was missed. |
| **Data** | Connection, Page, form, field mapping, ledger item. |
| **Constraints** | Provider permissions need the provider's review before use with the public. Provider credentials are encrypted. |
| **Dependencies** | CAS-LEA-01, CAS-LEA-04, an external provider. |
| **Permissions** | Manage the integration. Own-Page connection is a separate permission. |
| **Error conditions** | Expired authorization, missing permission, invalid signature, provider limit, mapping without contact method. |
| **Alternative scenarios** | The provider is unavailable: work is retried and health shows the problem. A Page is disconnected: history is kept. |
| **Acceptance criteria** | Every item offered by the provider ends in a visible state. **Live acceptance is outstanding:** tests use a simulated provider. |

<a id="cas-lea-06"></a>

#### CAS-LEA-06: Multi-source inquiries and project attribution

**Status:** Implemented (main line). Live provider identifiers still depend on Meta verification under CAS-LEA-05.

| Aspect | Specification |
|---|---|
| **Purpose** | Recognize that several inquiries come from one person, and decide which project each is about. |
| **Actors** | Agents, operations, managers. |
| **Functional behaviour** | Several inquiries stay separate and belong to one contact. The contact shows all inquiries. The source Page, form, ad and campaign are kept. A project is decided from a marked answer or from a mapping of ad, form, campaign or Page. |
| **Inputs** | Provider identifiers, a marked project question, mappings kept by an administrator. |
| **Outputs** | A project with the method that decided it, a conflict flag, counts of unique customers and repeat inquiries. |
| **Preconditions** | CAS-LEA-05 or another source supplies identifiers. Mappings exist. |
| **Business rules** | Inquiries are never merged into each other. A specific mapping outranks a general one. Contradictions are flagged and not guessed. A person's choice outranks the mapping. Later mapping changes do not rewrite history. |
| **Processing** | Attribution is decided once at intake. Concurrent inquiries of a new person are serialized, so that one contact is made. |
| **Data** | Lead source references, project mapping, attribution method. |
| **Constraints** | Campaign and ad names are not read from the provider yet. |
| **Dependencies** | CAS-LEA-01, CAS-CNT-01. |
| **Permissions** | Mapping needs administrative permission. Counts respect the viewer's scope. |
| **Error conditions** | Two projects named, unknown source, stale mapping version. |
| **Alternative scenarios** | No mapping matches: the project stays empty and the inquiry is listed for review. |
| **Acceptance criteria** | Nine simultaneous inquiries of one new person create one contact. Another team's inquiry is never revealed by a count. |

### 3.4 Engagement and follow-up

<a id="cas-eng-01"></a>

#### CAS-ENG-01: Activities and timeline

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Record what was done with a customer in a form that the whole team can use. |
| **Actors** | Agents, managers. |
| **Functional behaviour** | Log calls, messages, meetings and notes on a lead, contact or deal, correct own entries within rules, and read a merged timeline. |
| **Inputs** | Kind, time, outcome, text, related record. |
| **Outputs** | A timeline entry, an updated last contact, a possible first response. |
| **Preconditions** | The record is in scope. |
| **Business rules** | Customer contact and internal notes are different kinds. Only contact affects attention and first response. Opening a phone link is an attempt and is not proof of a conversation. |
| **Processing** | Validate, store, derive, publish an event. |
| **Data** | Activity with a link to its subject. |
| **Constraints** | No call recording or telephony integration. |
| **Dependencies** | CAS-CNT-01. |
| **Permissions** | Create activity on records in scope. |
| **Error conditions** | Future time, unknown subject, forbidden record. |
| **Alternative scenarios** | A contact is logged later: the entry carries the time at which it happened. |
| **Acceptance criteria** | A manager can see from the timeline when a customer was last actually contacted. |

<a id="cas-eng-02"></a>

#### CAS-ENG-02: Tasks, follow-up and escalation

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Turn the next step into a commitment with a person and a date. |
| **Actors** | Agents, team leaders, managers. |
| **Functional behaviour** | Create, complete and cancel tasks, a first-response task for each new lead, follow-up lists, reminders, and optional escalation of overdue tasks to a leader and then a manager. |
| **Inputs** | Title, due time, assignee, related record. |
| **Outputs** | Open and overdue lists, notifications, escalations. |
| **Preconditions** | The related record is in scope. |
| **Business rules** | An overdue task changes attention and never changes ownership. Escalation is opt-in. |
| **Processing** | A scheduled job evaluates due times. Completion records who and when. |
| **Data** | Task, reminder, escalation. |
| **Constraints** | No screen to reschedule or reassign a task yet. Follow-up sequences (cadences) are built and inactive until a company chooses them. |
| **Dependencies** | CAS-LEA-02, notifications. |
| **Permissions** | Create and complete tasks in scope. |
| **Error conditions** | Due time in the past, already completed, forbidden assignee. |
| **Alternative scenarios** | The assignee is absent: the leader sees the task in the team view. |
| **Acceptance criteria** | Every new assigned lead has a first-response commitment. No overdue task is invisible to its owner. |

<a id="cas-eng-03"></a>

#### CAS-ENG-03: Calendar and scheduling view

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Show commitments in time. |
| **Actors** | Agents, managers, operations. |
| **Functional behaviour** | Week and month views of viewings with transport and of dated tasks, in the organization's time zone. An optional one-way copy of viewings to a Google Calendar is prepared. |
| **Inputs** | Viewings, tasks, transport, time zone. |
| **Outputs** | A calendar with states and links. |
| **Preconditions** | Permission to see the underlying records. |
| **Business rules** | CASMIQ is the source. External calendars receive a copy without client names. Changes there do not come back. |
| **Processing** | Read from the owning modules. The copy runs in the background after commit. |
| **Data** | No own data for the internal view. External event references for the copy. |
| **Constraints** | The external copy has run only in test mode. |
| **Dependencies** | CAS-REA-02, CAS-ENG-02. |
| **Permissions** | As for each record. |
| **Error conditions** | External service refused or slow: the viewing is still valid and the copy is retried. |
| **Alternative scenarios** | No external calendar: the internal calendar is complete. |
| **Acceptance criteria** | A viewing appears at the right local time with its current state. |

<a id="cas-eng-04"></a>

#### CAS-ENG-04: Messaging channels

**Status:** Requires verification (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Bring customer conversations next to the record. |
| **Actors** | Agents, managers, administrator. |
| **Functional behaviour** | Receive Messenger and WhatsApp messages, link a conversation to a contact and a responsible person, show it in an inbox and optionally reply within the provider's permitted window. |
| **Inputs** | Provider events, text reply. |
| **Outputs** | A conversation, an unread state, an activity. |
| **Preconditions** | The channel is connected and the module is enabled. |
| **Business rules** | Replies are off by default. No template or bulk message is sent. Automation cannot message a customer. |
| **Processing** | Verify the signature, deduplicate, store, link, notify. A reply is sent only on a person's action. |
| **Data** | Conversation, message, channel connection. |
| **Constraints** | Tested with simulated providers. Attachments and templates are outside the first version. |
| **Dependencies** | CAS-CNT-01, CAS-LEA-03, external providers. |
| **Permissions** | Read and reply to conversations in scope. |
| **Error conditions** | Window closed, permission missing, provider refusal, unknown sender. |
| **Alternative scenarios** | The sender is unknown: the conversation waits to be linked to a contact. |
| **Acceptance criteria** | No message leaves without a person's action. **Live acceptance is outstanding.** |

### 3.5 Sales

<a id="cas-dea-01"></a>

#### CAS-DEA-01: Deals and pipeline

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Follow a sales opportunity to its result. |
| **Actors** | Agents, managers, administrator for stages. |
| **Functional behaviour** | Convert a qualified lead or add a deal, move it through configurable stages on a board or list, keep amount and expected close, and close it as won or lost. The default stages are New, Qualification, Viewing, Reservation, Proposal or offer, and Decision. |
| **Inputs** | Contact, title, amount, stage, expected close, reason. |
| **Outputs** | Stage history, pipeline totals, stalled deals. |
| **Preconditions** | A contact exists. |
| **Business rules** | Outcome is separate from stage. Won and lost are final. A lost deal needs a reason. A repeat inquiry can be linked to an open deal instead of creating another. Stages in use are archived and not deleted. |
| **Processing** | Version check, stage rule, history, event, then dependent figures. |
| **Data** | Deal (opportunity), stage, stage history. |
| **Constraints** | Closing does not post accounting entries or commission. |
| **Dependencies** | CAS-LEA-02, CAS-LEA-03. |
| **Permissions** | Create, move and close deals in scope. Stage editing is administrative. |
| **Error conditions** | Stale version, archived stage, missing reason, already closed. |
| **Alternative scenarios** | The property is on hold for another customer: the viewer sees this before promising the unit. |
| **Acceptance criteria** | Pipeline totals equal the sum of the deals that the viewer may open. |

<a id="cas-dea-02"></a>

#### CAS-DEA-02: Forecast and goals

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Compare the expected result with goals. |
| **Actors** | Managers, directors. |
| **Functional behaviour** | A weighted view of open deals by expected close, and monthly goals per person. |
| **Inputs** | Deals, stage weights, goals. |
| **Outputs** | Forecast and progress figures. |
| **Preconditions** | The module is chosen for the installation. |
| **Business rules** | Weights are visible, configurable defaults. A forecast is labelled as an estimate. |
| **Processing** | Arithmetic over deals in the viewer's scope. |
| **Data** | Goal, stage weight. |
| **Constraints** | No statistical or learned forecast. |
| **Dependencies** | CAS-DEA-01, CAS-RPT-02. |
| **Permissions** | View forecast, manage goals. |
| **Error conditions** | Deals without a date or amount are listed separately. |
| **Alternative scenarios** | No goals: the forecast is shown alone. |
| **Acceptance criteria** | A reader can reproduce the forecast from its deals and weights. |

### 3.6 Real estate operations

<a id="cas-rea-01"></a>

#### CAS-REA-01: Property records

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Give the team one reference for what can be sold, at what price and in what state. |
| **Actors** | Operations manager, managers, agents as readers. |
| **Functional behaviour** | Properties of type condo, house, lot, townhouse, commercial or other, with reference, project name, price, price history, availability, lot details and the date last checked. |
| **Inputs** | Reference, type, project, price, availability, area and lot facts. |
| **Outputs** | A searchable list, a property page, interested contacts, related viewings and deals. |
| **Preconditions** | The real estate solution is enabled. |
| **Business rules** | Availability is available, reserved, sold or withdrawn. "On hold" is derived from an open reservation. Price changes keep history. |
| **Processing** | Versioned updates with audit. List filters by text and availability. |
| **Data** | Property, price history, lot detail. |
| **Constraints** | A project is a text or picklist value and not an entity of its own. No search by budget, bedrooms or area. No listing portal. |
| **Dependencies** | CAS-CNT-01. |
| **Permissions** | View properties. Price and availability need a specific permission. |
| **Error conditions** | Duplicate reference, stale version, invalid price. |
| **Alternative scenarios** | No list price recorded: the page says so instead of showing zero. |
| **Acceptance criteria** | An agent and a manager see the same price and availability at the same moment. |

<a id="cas-rea-02"></a>

#### CAS-REA-02: Property viewings (trippings)

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Plan, confirm and record visits to a property. |
| **Actors** | Agents, managers, clients as attendees. |
| **Functional behaviour** | Request or schedule a viewing for a contact and property, confirm it, reschedule, cancel, record attendance and outcome. |
| **Inputs** | Contact, property, time, meeting place, agent, outcome. |
| **Outputs** | A viewing in the calendar and timeline, a follow-up task, outcome statistics. |
| **Preconditions** | The property and contact exist, and the agent is present. |
| **Business rules** | States are requested, scheduled, completed, no-show and cancelled. By default the requester does not confirm their own request. Availability is checked again when the viewing is confirmed. Outcomes are interested, not interested, needs follow-up or reserved. |
| **Processing** | The property is locked while it is checked, so two confirmations cannot both rely on old facts. |
| **Data** | Viewing, outcome, attendance. |
| **Constraints** | The term shown can be localized. |
| **Dependencies** | CAS-REA-01, CAS-ENG-02, CAS-REA-04. |
| **Permissions** | Request, confirm and complete are separate. |
| **Error conditions** | Property withdrawn or sold, agent absent, time conflict, stale version. |
| **Alternative scenarios** | The client does not arrive: a no-show is recorded and a follow-up is proposed. |
| **Acceptance criteria** | A viewing for an unavailable property cannot be confirmed unnoticed. |

<a id="cas-rea-03"></a>

#### CAS-REA-03: Reservations (holds)

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Hold a property for one customer for a limited time under control. |
| **Actors** | Agents, approvers, operations. |
| **Functional behaviour** | Request a hold, approve or reject it, convert it into a sale step, release it or let it expire. |
| **Inputs** | Property, contact, deal, duration, reason. |
| **Outputs** | A hold with an expiry, a derived on-hold state, notices. |
| **Preconditions** | The module is chosen for the installation. The property is available. |
| **Business rules** | One open hold per property. A default and a maximum duration apply. The hold does not change the stored availability. Approval is not given by the requester, unless an organization's policy allows a solo owner to act directly. |
| **Processing** | A unique guard in the database prevents two open holds. A scheduled job expires holds. |
| **Data** | Reservation, approval. |
| **Constraints** | No payment is taken. No contract is concluded. |
| **Dependencies** | CAS-REA-01, CAS-REQ-01, CAS-DEA-01. |
| **Permissions** | Request and decide are separate. |
| **Error conditions** | Already on hold, not available, duration too long, self-approval. |
| **Alternative scenarios** | Another customer is interested: the interest is recorded and the agent is told when the hold ends. |
| **Acceptance criteria** | Two simultaneous requests cannot both become open holds for the same property. |

<a id="cas-rea-04"></a>

#### CAS-REA-04: Transport for viewings

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Bring people to a viewing with a known vehicle and driver. |
| **Actors** | Agents, dispatcher, driver as a named resource. |
| **Functional behaviour** | Request transport for a viewing, assign driver and vehicle, confirm, complete, and warn when the viewing changes. |
| **Inputs** | Viewing, pickup place and time, passengers by kind, driver, vehicle. |
| **Outputs** | A dispatch list, a checklist, reminders. |
| **Preconditions** | The viewing exists. |
| **Business rules** | Capacity and overlap are checked. If the viewing changes after assignment, the request is flagged. |
| **Processing** | State changes with history, scheduled reminders. |
| **Data** | Transport request, driver, vehicle. |
| **Constraints** | No route optimization or location tracking. |
| **Dependencies** | CAS-REA-02. |
| **Permissions** | Request for own viewings. Dispatch is separate. |
| **Error conditions** | Vehicle in use, driver absent, capacity exceeded, viewing cancelled. |
| **Alternative scenarios** | No vehicle is free: the request stays visible as unassigned. |
| **Acceptance criteria** | The agent can see from the viewing whether transport is confirmed. |

### 3.7 Workflow and automation

<a id="cas-req-01"></a>

#### CAS-REQ-01: Requests and approvals

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Handle internal requests and decisions as records with accountable approvers. |
| **Actors** | Any employee as requester, approvers, fulfilling staff, administrator for types. |
| **Functional behaviour** | Two related functions. **Approvals** are single decisions about a record. **Requests** are typed forms with one to five approval steps, comments, return for correction, and fulfilment. Types and approvers are configuration. |
| **Inputs** | Request type, form values, needed-by date, decision, reason. |
| **Outputs** | Status, decision history, notifications, a fulfilled request. |
| **Preconditions** | A published request type and at least one eligible approver. |
| **Business rules** | No one approves their own request. A type is versioned, and a running request keeps the version with which it began. Delegation is time-limited. Unanswered steps escalate. |
| **Processing** | Submit, find the approver by list, unit manager or role, record the decision, move to the next step or fulfilment. |
| **Data** | Request type and version, request, step, decision, delegation. |
| **Constraints** | Steps are sequential. There is no visual designer and no external approver. |
| **Dependencies** | CAS-ORG-01, notifications. |
| **Permissions** | Create own requests. Decide only where eligible. Administer types. |
| **Error conditions** | No eligible approver, self-approval, already decided, type retired. |
| **Alternative scenarios** | Approver absent: the delegate or the escalation level decides. The information is incomplete: the request is returned and not rejected. |
| **Acceptance criteria** | For each decision it is known who decided, when, on which version and why. |

<a id="cas-wfl-01"></a>

#### CAS-WFL-01: Rule-based automation and business rules

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Let an organization automate routine internal reactions safely. |
| **Actors** | Operations manager, administrator, individuals for personal rules. |
| **Functional behaviour** | "When this happens, if these conditions hold, do that." Triggers include lead created, status changed, lead unclaimed, deal stage changed, task or viewing completed and message received. Actions create a task, notify in the application, add a note or enrol in a follow-up sequence. Separate business-rule domains hold decisions such as what happens when a subscription is overdue. |
| **Inputs** | Trigger, conditions, actions, version, author. |
| **Outputs** | Created tasks and notices, a run history with matched, skipped or failed and the reason. |
| **Preconditions** | The rule is published and enabled. Its owner still has access to the record. |
| **Business rules** | A rule runs at most once for an event. A rule cannot start another rule. Actions are an allow-list: **a rule never messages a customer, changes an owner or status, or deletes.** Versions pass draft, review, approval and publication, and can be rolled back. Publication by a second person applies where governed. A rule can do no more than its author. |
| **Processing** | The event is stored with the business change. A runner picks it up each minute, checks guards and conditions, runs actions and records the result. |
| **Data** | Rule, version, run, event. |
| **Constraints** | Limits on conditions, actions, rules and runs. No branching, waiting or human steps inside a rule. No visual process designer. |
| **Dependencies** | CAS-PLT-02, CAS-ENG-02. |
| **Permissions** | Manage, review and publish are separate. Personal rules are bounded by personal capability. |
| **Error conditions** | Invalid condition, too many runs, record no longer accessible, failed action. |
| **Alternative scenarios** | A burst of events: limits stop the rule and the history says so. |
| **Acceptance criteria** | Replaying an event does not repeat its action. Every automatic change can be traced to a rule version. |

<a id="cas-wfl-02"></a>

#### CAS-WFL-02: Workflow Studio integration

**Status:** Planned (no code).

| Aspect | Specification |
|---|---|
| **Purpose** | Run business processes that branch, wait for people and last for days or weeks. |
| **Actors** | Process designer, process owner, participants. |
| **Functional behaviour** | Proposed: design a process visually, publish a version, start it from a CASMIQ event or command, assign human tasks inside CASMIQ, call authorized capabilities and monitor instances. |
| **Inputs** | Process definition, starting event, human decisions, timers. |
| **Outputs** | Process instances with state and history, CASMIQ tasks and requests. |
| **Preconditions** | An integration contract, a service identity and an approved capability scope. |
| **Business rules** | Proposed: CASMIQ remains the authority for records, permissions and valid transitions. A process asks and CASMIQ decides. Existing limits of automation on customer contact and ownership remain until changed by an explicit decision. |
| **Processing** | Proposed: event out, command in, idempotency key, compensation for partial failure. |
| **Data** | Definitions and instances belong to Workflow Studio. Business records stay in CASMIQ. |
| **Constraints** | Not designed in detail. CAS-WFL-01 remains the simple, always available option. |
| **Dependencies** | CAS-PLT-02, [Workflow Studio](../workflow-studio/README.md). |
| **Permissions** | Proposed: a process runs under a declared identity with its own grants and never with an administrator's. |
| **Error conditions** | Proposed: timeout, refused command, version conflict, engine unavailable. |
| **Alternative scenarios** | The engine is unavailable: CASMIQ continues, and waiting steps can be completed by a person. |
| **Acceptance criteria** | Proposed: a pilot process (viewing request to transport to follow-up) completes, survives a restart and can be audited in both systems. |

### 3.8 Reporting and analytics

<a id="cas-rpt-01"></a>

#### CAS-RPT-01: Operational dashboards and reports

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Give each role trustworthy figures and a way to the records behind them. |
| **Actors** | All roles within their scope. |
| **Functional behaviour** | Dashboards, sales progress, lead flow, first response, workload, performance, viewing to closing, campaign results, request reports, saved views and personal dashboards, a report catalogue and exports. |
| **Inputs** | Period, grouping, filters, the viewer's scope. |
| **Outputs** | Figures, comparison with the previous period, charts with a table form, drill-down, files. |
| **Preconditions** | Permission for the report category. |
| **Business rules** | One definition per figure in a metric dictionary. Totals are counted over the viewer's scope. Unique customers are not added up across groups. |
| **Processing** | Calculated by the database at the time of reading. Charts explain their figures in text. |
| **Data** | Reads from the owning modules. Saved views and dashboards store a definition and not results. |
| **Constraints** | Some definitions run on proposed defaults until the business confirms them. |
| **Dependencies** | CAS-ACC-01, all operational modules. |
| **Permissions** | Report category permissions and data scope. |
| **Error conditions** | Range too long, forbidden category, no data. |
| **Alternative scenarios** | No data: the report says so and does not show a misleading zero trend. |
| **Acceptance criteria** | The number of records behind a figure equals the figure. |

<a id="cas-rpt-02"></a>

#### CAS-RPT-02: In-app Report Studio

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Let a business user compose, save, share and print a report without code. |
| **Actors** | Managers, operations, directors, agents for personal reports. |
| **Functional behaviour** | A grid designer with figure, bar, line, pie, donut, table and text widgets, templates by category, personal, shared and team reports, versions, import and export of definitions, live view and snapshots, print layout. |
| **Inputs** | A choice of dataset, measures, grouping, filters, layout. |
| **Outputs** | A report definition, a rendered report, a snapshot. |
| **Preconditions** | The module is enabled. The user may read the dataset. |
| **Business rules** | A definition contains no query language and no data. **A shared live report is recalculated for each viewer under their own permission.** A snapshot shows what its author chose to freeze and is marked as such. |
| **Processing** | Validate the definition against a schema and the dataset registry, authorize, aggregate with a row limit, render. |
| **Data** | Report definition, version, share, snapshot. |
| **Constraints** | No joins across datasets, undo, scheduled delivery or server-made PDF. |
| **Dependencies** | CAS-RPT-01, module dataset providers. |
| **Permissions** | Create, share and publish by category. |
| **Error conditions** | Unknown field after a module change, forbidden dataset, limit exceeded. |
| **Alternative scenarios** | A module is switched off: its widget explains why it is empty and the rest of the report works. |
| **Acceptance criteria** | Two viewers with different scope see different correct figures in the same live report. |

<a id="cas-rpt-03"></a>

#### CAS-RPT-03: My Reports and prompt-to-template

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Produce a routine personal update in minutes. |
| **Actors** | Agents, team leaders. |
| **Functional behaviour** | Choose or describe a report, for example a weekly sales update. Words are matched to a template on the page. The author adds highlights, blockers and next steps, then sends it in the application or exports it. |
| **Inputs** | A phrase or a template, a period, own comments. |
| **Outputs** | A report with figures, a rule-made summary and the author's text. |
| **Preconditions** | The bundled plugin is installed and enabled. |
| **Business rules** | **No AI service is used** and the page says so. The figures come from CASMIQ. The author's text is marked as the author's. |
| **Processing** | Keyword matching in the browser, then authorized data requests. |
| **Data** | Draft, sent report, saved set-up. |
| **Constraints** | Not a language model: unusual wording may not match. |
| **Dependencies** | CAS-RPT-01, CAS-PLT-01. |
| **Permissions** | Own data, sending to permitted recipients. |
| **Error conditions** | No match, plugin disabled, recipient not permitted. |
| **Alternative scenarios** | No match: the person browses templates. |
| **Acceptance criteria** | The report can be made without typing any figure by hand. |

<a id="cas-rpt-04"></a>

#### CAS-RPT-04: Report Studio product and generative analytics

**Status:** Planned (no code).

| Aspect | Specification |
|---|---|
| **Purpose** | Offer reporting and AI-assisted analytics as a reusable technology for CASMIQ and other applications. |
| **Actors** | Analysts, managers, application developers. |
| **Functional behaviour** | Proposed: ask a question in words, receive a proposed definition over authorized datasets, inspect and save it, and optionally receive a drafted interpretation that cites its figures. |
| **Inputs** | A question, a dataset catalogue, the viewer's authorization, brand settings. |
| **Outputs** | A definition, a rendered report, a labelled narrative. |
| **Preconditions** | A dataset contract, an approved AI provider position, evaluation data. |
| **Business rules** | Proposed: AI writes a definition, not a query and not a number. Calculation stays in the owning application. A narrative statement must refer to a displayed figure. |
| **Processing** | Proposed: question, definition, validation, authorization, calculation, rendering, interpretation, check. |
| **Data** | Definitions, datasets described by metadata. |
| **Constraints** | Extraction from CASMIQ has not started. A second consumer is the agreed trigger. |
| **Dependencies** | CAS-RPT-02, [Report Studio](../report-studio/README.md), [MJETHRO-AI](../mjethro-ai/README.md). |
| **Permissions** | Proposed: the same per-viewer authorization as CAS-RPT-02. |
| **Error conditions** | Proposed: ambiguous question, unavailable dataset, unsupported claim in the narrative. |
| **Alternative scenarios** | No AI available: the designer and templates work unchanged. |
| **Acceptance criteria** | Proposed: figures in a generated report equal the same report built by hand. Unsupported statements are rejected in evaluation. |

### 3.9 AI assistance

<a id="cas-aia-01"></a>

#### CAS-AIA-01: JANE conversation interface

**Status:** Prototype (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Provide the place in CASMIQ where people talk with the assistant, usable beside their work. |
| **Actors** | Any user for whom the assistant is enabled. |
| **Functional behaviour** | Three modes of one conversation: a side panel, a workspace pane beside the page and a full page, which is also the phone view. Suggested questions, text, record cards, opening of pages and proposals. The current page or record can be used as context and is shown to the person. |
| **Inputs** | A message, the current page and record reference. |
| **Outputs** | A reply made of text, named presentations and proposals. CASMIQ renders the records. |
| **Preconditions** | The build and installation enable it. |
| **Business rules** | A reply cannot contain record values for a card: it names what to show, and **CASMIQ loads it with the person's own access**. It cannot carry HTML, script or an address. Simulated replies are always labelled. |
| **Processing** | Validate the reply against the message contract, check names, parameters and permission in the page, load data through the normal API, render. |
| **Data** | The conversation is in memory only in this prototype. |
| **Constraints** | **Replies on the main line are scripted. No AI model is connected.** Off by default. |
| **Dependencies** | CAS-WSP-01, CAS-PLT-02. |
| **Permissions** | The person's own permission for every record. |
| **Error conditions** | Unknown presentation, forbidden record, malformed reply: an explanation is shown and nothing is opened. |
| **Alternative scenarios** | The assistant is off: the interface is not shown and nothing else changes. |
| **Acceptance criteria** | No reply can display or open something that the person could not open themselves. Every simulated reply is labelled. |

<a id="cas-aia-02"></a>

#### CAS-AIA-02: JANE live connection and delegated identity

**Status:** Requires verification (main line, off by default). Code and tests are on `main`. A live run of deployed CASMIQ against the real assistant runtime was not verified in this edition.

| Aspect | Specification |
|---|---|
| **Purpose** | Let an external assistant runtime read CASMIQ for one person, for one question, and no further. |
| **Actors** | A user who has given consent, the assistant runtime, administrator. |
| **Functional behaviour** | The CASMIQ server brokers each turn. It issues a short-lived, opaque, revocable grant from the person's session, sends the question to the runtime over a signed channel, serves the runtime's authorized reads, validates the reply, and shows use and limits. |
| **Inputs** | Consent, message, page and record reference, signed read requests. |
| **Outputs** | A validated reply, usage information, an audit trail that names person and assistant. |
| **Preconditions** | The module, the organization and the role are enabled. The person has connected the assistant. The runtime is registered. |
| **Business rules** | The browser never talks to the runtime. The effective right is the intersection of a fixed read list, the grant and the person's current permissions. Writing is not delegated. The grant ends with the question, the session, a change of access or a cancellation. |
| **Processing** | Check, issue, sign, wait with a deadline, serve reads, validate, revoke, audit. Repeating a message does not run it twice. |
| **Data** | Grant (stored only as a hash), consent, run reference, audit entries without message content. |
| **Constraints** | Built and tested against a simulated runtime. **Not run end to end with MJETHRO-AI. Synthetic data only.** Conversations are not stored durably. |
| **Dependencies** | CAS-ACC-01, CAS-PLT-02, [MJETHRO-AI](../mjethro-ai/README.md). |
| **Permissions** | Separate enablement per installation, organization and role. |
| **Error conditions** | Not connected, limit reached, timeout, invalid reply, runtime unavailable, cancelled. |
| **Alternative scenarios** | The runtime is down: the person is told and CASMIQ works normally. |
| **Acceptance criteria** | A permission removed during a conversation is effective at the next read. The assistant cannot reach an operation outside the list. |

<a id="cas-aia-03"></a>

#### CAS-AIA-03: Relationship summary pilot

**Status:** Prototype (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Summarize the recent history of a contact before a call. |
| **Actors** | Agents, managers in a demonstration. |
| **Functional behaviour** | Read-only summary with the period and the number of items used. The default provider is a local template that makes no network call. |
| **Inputs** | Contact timeline items in scope. |
| **Outputs** | A labelled summary, not stored as a fact. |
| **Preconditions** | The module is enabled and the organization is a demonstration organization. |
| **Business rules** | Only what the viewer may read is used. An external provider is possible only for demonstration organizations behind explicit switches. |
| **Processing** | Select items, reduce, summarize, label. |
| **Data** | No new business data. |
| **Constraints** | Off by default. Not evaluated for quality. |
| **Dependencies** | CAS-CNT-01. |
| **Permissions** | View the contact and use the summary. |
| **Error conditions** | Limit reached, provider error, too little history. |
| **Alternative scenarios** | Little history: the summary says so. |
| **Acceptance criteria** | No summary contains an item that the viewer may not read. |

<a id="cas-aia-04"></a>

#### CAS-AIA-04: Conversational operations with confirmation

**Status:** Implemented (main line). The first case is a prefilled task form that the person saves. Live AI use still depends on CAS-AIA-02.

| Aspect | Specification |
|---|---|
| **Purpose** | Prepare changes from a conversation and let the person make them. |
| **Actors** | Users of the assistant. |
| **Functional behaviour** | The assistant proposes. CASMIQ opens its own form with the values. The person checks, changes and saves. A follow-up task is the first case. A viewing with transport is described in the contract and not yet read by CASMIQ. |
| **Inputs** | A request in words, values from authorized reads, missing or ambiguous fields. |
| **Outputs** | A prefilled form and, after the person saves, a normal record. |
| **Preconditions** | CAS-AIA-02 for live use. The scripted prototype shows the same step without AI. |
| **Business rules** | A proposal is never reported as done. An ambiguous name is not turned into a record number. Higher risk classes need stronger confirmation. Some operations are never offered. |
| **Processing** | Propose, validate, show, edit, submit under normal rules, audit as the person's action. |
| **Data** | No own record. The result belongs to the owning module. |
| **Constraints** | Tasks only. Manual creation has no idempotency key in several modules, which must be closed before direct execution is considered. |
| **Dependencies** | CAS-AIA-02, CAS-PLT-02, CAS-ENG-02. |
| **Permissions** | The person's permission for the operation. |
| **Error conditions** | Missing field, record not visible, form refused by validation. |
| **Alternative scenarios** | The person dismisses the proposal: nothing is saved. |
| **Acceptance criteria** | No record changes without a person's explicit submission. |

### 3.10 Intelligent matching

<a id="cas-mat-01"></a>

#### CAS-MAT-01: Interest and requirement foundation

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Record which customers care about which properties, and the facts that a match would use. |
| **Actors** | Agents, managers. |
| **Functional behaviour** | Link a contact to a property with a level of interest, a note, the inquiry and the deal. Record budget, timeline, financing and area on the lead. See interested contacts on a property. |
| **Inputs** | Contact, property, level, note, qualification facts. |
| **Outputs** | Interest lists in both directions. |
| **Preconditions** | Contact and property exist and are in scope. |
| **Business rules** | One consolidated interest per contact and property. An interest from an inquiry that the viewer may not see is hidden. |
| **Processing** | Stored by a person. Nothing is inferred. |
| **Data** | Property interest, qualification facts. |
| **Constraints** | Requirements are not a structured profile: type, bedrooms, area range and location preference cannot be searched against inventory. |
| **Dependencies** | CAS-REA-01, CAS-LEA-02. |
| **Permissions** | Record interest on contacts in scope. |
| **Error conditions** | Interest exists in a record that the viewer may not see. |
| **Alternative scenarios** | A property becomes unavailable: agents with interested customers can be found. |
| **Acceptance criteria** | Interest recorded on either side is visible on both, within scope. |

<a id="cas-mat-02"></a>

#### CAS-MAT-02: Intelligent matching

**Status:** Conceptual (no code).

| Aspect | Specification |
|---|---|
| **Purpose** | Propose suitable properties for a customer, or suitable customers for a property, with reasons that an agent can check. |
| **Actors** | Agents, managers, JANE as a channel. |
| **Functional behaviour** | Direction set by the owner: create query filters from the need, let AI analyze the results, and act as a qualified recommender with a formatted, presentable result. Proposed details: show reasons and mismatches, let the agent shortlist or reject with a reason, and re-run when price, availability or needs change. |
| **Inputs** | A structured requirement profile, property attributes, availability, earlier feedback. |
| **Outputs** | A presentable recommendation: the filters used, the recommended records in order, reasons, mismatches and unknown values. Also a shortlist and feedback data. |
| **Preconditions** | Structured requirements, attribute search and enough complete property records. |
| **Business rules** | Proposed: hard constraints first. Unavailable property is never proposed as available. Missing data is shown as unknown and not as a mismatch. Protected characteristics and proxies for them are not used. The agent decides what to send. |
| **Processing** | Proposed: build and confirm the filters, run the authorized query, give the AI the results with a clear instruction, check its reasons against the records, present, collect feedback. A simple rule-based ranking serves as the baseline for evaluation. |
| **Data** | Requirement profile, match result, feedback. None exist. |
| **Constraints** | **Nothing is implemented.** Ownership between CASMIQ and MJETHRO-AI is undecided. |
| **Dependencies** | CAS-MAT-01, CAS-REA-01, CAS-AIA-02 as an optional channel. |
| **Permissions** | Proposed: only records that the person may read take part. |
| **Error conditions** | Proposed: too few facts, no eligible property, conflicting constraints, AI unavailable (the filtered list is shown without a recommendation). |
| **Alternative scenarios** | No match: the closest near-misses with the constraint that failed. |
| **Acceptance criteria** | Proposed: the same filters return the same records. No recommendation contains a record that the query did not return. Every reason can be checked against a value in the record. The AI performs better than the rule-based baseline. Agents judge an agreed share of the top results as relevant in a labelled test set. |

### 3.11 Documents and data exchange

<a id="cas-doc-01"></a>

#### CAS-DOC-01: Documents and templates

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Keep files with the record they belong to and produce consistent documents. |
| **Actors** | Agents, managers, operations manager for templates. |
| **Functional behaviour** | Private files on contacts, leads and deals, client folders, company files, versioned Word templates with merge fields, generation, and optional external storage sources. |
| **Inputs** | File, category, template, record values. |
| **Outputs** | A stored file with a fingerprint, a generated document. |
| **Preconditions** | The record is in scope. The file type and size are allowed. |
| **Business rules** | Files are never public. Legal and financial outputs stay a draft until approved. A published template version is not changed. |
| **Processing** | Validate, fingerprint, store, link, audit download. |
| **Data** | Document, template, version, storage source. |
| **Constraints** | No electronic signature. External storage providers need verification with a real account. |
| **Dependencies** | CAS-REQ-01. |
| **Permissions** | As for the record, plus template management. |
| **Error conditions** | Type not allowed, missing merge field, storage unavailable. |
| **Alternative scenarios** | A field is missing: the page lists what is missing and where to correct it. |
| **Acceptance criteria** | A person without access to the record cannot download its file by address. |

<a id="cas-dat-01"></a>

#### CAS-DAT-01: Import, export and saved views

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Move data in and out under control and keep useful selections. |
| **Actors** | Operations, managers, all users for views. |
| **Functional behaviour** | Spreadsheet import with mapping, preview and safe repetition. Export as CSV, Excel or Word. Saved filters. |
| **Inputs** | File and mapping, filter and columns. |
| **Outputs** | Import result per row, a time-limited download, a saved view. |
| **Preconditions** | Import or export permission. |
| **Business rules** | Large exports, and exports that contain contact details, need approval. A download is limited in number and time. An export contains only what the requester may see. |
| **Processing** | Preview without change, commit in blocks, record the result. Exports are generated and audited. |
| **Data** | Import, import row, export request, saved view. |
| **Constraints** | Row limits per file. |
| **Dependencies** | CAS-LEA-01, CAS-REQ-01. |
| **Permissions** | Import, export and approve are separate. |
| **Error conditions** | Bad header, duplicate, too many rows, expired download. |
| **Alternative scenarios** | The import stops halfway: repeating it continues without duplicates. |
| **Acceptance criteria** | Preview and commit agree. No export passes around the viewer's scope. |

### 3.12 Platform

<a id="cas-plt-01"></a>

#### CAS-PLT-01: Module system, plugins and configuration

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Change what an installation offers without changing its code. |
| **Actors** | Operator, site administrator, plugin author. |
| **Functional behaviour** | Every feature is a module with a manifest. Modules can be enabled for a deployment and an organization. Bundled plugins declare required grants and are installed, enabled, disabled or removed. Settings, branding and picklists are versioned. |
| **Inputs** | Manifest, module choice, settings, grants. |
| **Outputs** | Available routes, screens, jobs and permissions. |
| **Preconditions** | Dependencies are enabled. |
| **Business rules** | A module cannot be enabled without its dependencies, or disabled while others need it. Switching off keeps the data. A disabled module refuses its routes on the server. |
| **Processing** | Three gates: deployment, organization, plugin. Architecture tests enforce the direction of dependencies. |
| **Data** | Module state, plugin installation, setting version. |
| **Constraints** | Only bundled plugins. Remote plugins are planned. |
| **Dependencies** | None. |
| **Permissions** | Module and plugin administration. |
| **Error conditions** | Missing dependency, incompatible version, failed installation. |
| **Alternative scenarios** | A plugin fails: it is isolated in a failed state and the application continues. |
| **Acceptance criteria** | A request to a disabled module is refused whatever the screen shows. |

<a id="cas-plt-02"></a>

#### CAS-PLT-02: API, events, webhooks and capability catalog

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Let the user interface, other systems and assistants use the same governed operations. |
| **Actors** | Frontend, integrators, assistants, automation. |
| **Functional behaviour** | A versioned HTTP API described in OpenAPI, versioned domain events, signed outgoing webhooks, machine tokens, and a catalog that describes operations in business terms with permission and risk. |
| **Inputs** | Requests, event subscriptions, tokens. |
| **Outputs** | JSON resources, problem documents, signed deliveries, catalog entries. |
| **Preconditions** | Authentication and an enabled module. |
| **Business rules** | Contracts are versioned. Errors have stable codes. Webhooks carry an allow-list of events. A catalog entry must exist as a real operation. |
| **Processing** | Validation, authorization, domain service, transaction, audit and event, resource. |
| **Data** | Event outbox, delivery, token (hash only), catalog file. |
| **Constraints** | Machine tokens and webhooks are off by default. Several create operations lack an idempotency key. |
| **Dependencies** | CAS-ACC-01. |
| **Permissions** | Token scopes, webhook administration. |
| **Error conditions** | Validation, stale version, forbidden, rate limit, module disabled. |
| **Alternative scenarios** | A receiver is down: delivery is retried with backoff and then parked for review. |
| **Acceptance criteria** | Every documented operation exists and is checked by tests against the contract. |

<a id="cas-plt-03"></a>

#### CAS-PLT-03: Audit, privacy and retention

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Make important actions traceable and personal data manageable. |
| **Actors** | Privacy officer, directors, administrators. |
| **Functional behaviour** | Append-only audit, export of a person's data, anonymization and erasure, a request register, consent records and retention classes. |
| **Inputs** | Business actions, privacy request, retention choice. |
| **Outputs** | Audit history, a personal data file, evidence of completion. |
| **Preconditions** | The matching role. |
| **Business rules** | An audit entry is written in the same transaction as the change. Sensitive values are left out of logs. Retention classes are off until an organization decides the period. |
| **Processing** | Collect from each module through a contract, preview, confirm, apply, record. |
| **Data** | Audit entry, privacy request, consent. |
| **Constraints** | Legal review of notices, terms and periods is outstanding. |
| **Dependencies** | All modules through contracts. |
| **Permissions** | Separate privacy and audit permissions. |
| **Error conditions** | Record under obligation to keep, partial failure. |
| **Alternative scenarios** | A module is disabled: its personal data is still included. |
| **Acceptance criteria** | An important change without an audit entry is not possible, because both succeed or fail together. |

<a id="cas-plt-04"></a>

#### CAS-PLT-04: Provisioning, subscription and operations

**Status:** Implemented (main line).

| Aspect | Specification |
|---|---|
| **Purpose** | Install, run and maintain one isolated installation per customer. |
| **Actors** | Operator, site administrator. |
| **Functional behaviour** | Guided first set-up, checks before a release, migration inspection, backup tools, health and status pages, subscription state with seats and modules, and error forwarding. |
| **Inputs** | Configuration, release, subscription term, seat limit. |
| **Outputs** | A working installation, health information, a read-only state when suspended. |
| **Preconditions** | A prepared host and database. |
| **Business rules** | Releases are made by a person. Destructive database statements need explicit approval. Suspension keeps data and holds new leads. Billing is manual. |
| **Processing** | Inspect, back up, migrate, verify, switch, verify again. |
| **Data** | Subscription, health record, release record. |
| **Constraints** | No automated billing. **No production customer installation is live.** Restoration has not been proven on the target host. |
| **Dependencies** | CAS-PLT-01. |
| **Permissions** | Operator tools outside the application, and limited status inside. |
| **Error conditions** | Failed check, pending migration, unhealthy scheduler, seat limit reached. |
| **Alternative scenarios** | A check fails before the switch: the running release is unchanged. |
| **Acceptance criteria** | An installation can be recreated from documented steps and a verified backup. |

<a id="cas-plt-05"></a>

#### CAS-PLT-05: Self-service access and public demonstration

**Status:** Implemented (main line). Public demonstration is live with sample data. The landing page says free trials open soon.

| Aspect | Specification |
|---|---|
| **Purpose** | Let a prospect understand, try and request CASMIQ without help. |
| **Actors** | Visitor, new customer, evaluator, operator. |
| **Functional behaviour** | A public site, a read-only demonstration with fictional companies and several roles, a verified request for a workspace, activation, a trial state, a first-steps checklist and page guides. |
| **Inputs** | Chosen example company and view, sign-up details, business type. |
| **Outputs** | A time-limited read-only session, a request, an activated workspace. |
| **Preconditions** | The installation allows it. The example companies contain only synthetic people. |
| **Business rules** | A public session cannot write or reach administrative functions. A new customer receives a separate installation that an operator provisions. Trial length and price are not decided. |
| **Processing** | Verify address, record request, provision, activate by link, guide. |
| **Data** | Workspace request, demonstration session, checklist. |
| **Constraints** | Provisioning is not automatic. The complete path has been walked on local installations only. |
| **Dependencies** | CAS-PLT-04, CAS-ORG-01. |
| **Permissions** | Public functions only for visitors. |
| **Error conditions** | Demonstration closed, expired session, unverified address. |
| **Alternative scenarios** | The demonstration is closed: open sessions end and sign-in remains. |
| **Acceptance criteria** | A visitor can look and can never change data. |

## 4. Non-functional specifications

**Established** means that the requirement is enforced in code, by a test or by an accepted decision. **Recommended** means that it is proposed here and needs approval.

| Area | Requirement | Standing | Evidence or gap |
|---|---|---|---|
| **Performance** | A list of 25 records costs the same number of database statements as a list of 5, below a fixed ceiling | Established | Automated query-budget tests over the main lists, dashboards and reports |
| | Main lists do not scan large tables at an assumed volume of 50,000 leads per organization | Established as a test, the volume is an assumption | Execution-plan tests on MySQL and MariaDB. The real volume per customer is an open decision |
| | The initial page stays inside a compressed size budget | Established | A size check with explicit limits. The self-service line exceeded one limit slightly when last measured |
| | Response time objectives for users, for example 95% of list reads under 500 ms on the production host | Recommended | No production host has been measured |
| **Security** | Every operation is authorized on the server, in the organization's context, and fails closed | Established | Central authorization, scoped queries, isolation tests |
| | Second factor for administrative roles | Established | Enforced before other use |
| | Secrets are encrypted at rest and left out of logs | Established | Encrypted integration credentials, log redaction, tests |
| | Independent security assessment before the first customer with real data | Recommended | An internal assurance programme exists. No external test has been made |
| **Scalability** | One isolated installation per customer company | Established | Accepted architecture decision |
| | Horizontal scaling of one installation | Recommended to define | Not needed for the first customers, and not tested |
| **Reliability** | A business change, its audit entry and its event succeed or fail together | Established | Transactional outbox and tests |
| | Background work can be repeated without a second effect | Established for intake, events, rules and deliveries | Unique keys and idempotent handlers |
| | Service level objective for availability | Recommended | Depends on the host, monitoring and support hours |
| **Availability and recovery** | Recovery point and recovery time objectives | Decided as initial objectives, not proven | A restore drill on the target host is outstanding |
| **Maintainability** | Module boundaries and dependency direction are enforced | Established | Architecture tests fail when a forbidden dependency is added |
| | New domain behaviour is developed with tests | Established | Accepted decision and test suite |
| **Extensibility** | Features are modules with a manifest. Add-ons are plugins with grants | Established | Module registry, plugin contracts |
| **Usability** | Main work can be done at a width of 390 pixels with touch targets of about 44 pixels | Established | Design rules and browser tests |
| | Usability test with real agents and agreed success rates | Recommended | Not carried out |
| **Accessibility** | Target WCAG 2.2 level AA, with keyboard use, focus management and text alternatives for charts | Established as a target | Automated and component tests. No external audit |
| **Observability** | Health endpoint, status page, scheduled-job heartbeat, request identifiers, error forwarding | Established in code | Alerting must be connected on the real host |
| **Compatibility** | MariaDB 11.8 and MySQL 8.4 | Established for tests | PostgreSQL and SQLite are exercised for portability and are not a supported production promise |
| | Current evergreen browsers | Recommended wording | Browser tests use Chromium. Other engines need a test pass |
| **Localization** | Organization time zone, currency and vocabulary. UTC storage | Established in part | The interface is in English. Filipino interface text is not available |

## 5. Product and experience design

### 5.1 Information architecture

The interface is organized by **work**, not by database table.

```mermaid
flowchart LR
    H["Home<br/>launchpad, My Day, Team"] --> L["Leads<br/>leads, handovers, inbox"]
    H --> C["Contacts<br/>contacts, companies"]
    H --> D["Deals<br/>deals, properties, viewings,<br/>reservations, transport"]
    H --> T["Tasks<br/>tasks, follow-up, approvals,<br/>requests, cadences"]
    H --> K["Calendar"]
    H --> DO["Documents"]
    H --> R["Reports<br/>monitor, analyze, build and publish"]
    H --> S["Setup<br/>company, people, modules,<br/>integrations, rules, system"]
```

### 5.2 Navigation principles

- A person lands on the page that answers "what should I do now?" for their role.
- Area tabs show neighbours of the current work. A deal is one tab away from the property, the viewing and the hold that concern it.
- Workspaces filter navigation for people with several responsibilities. They never change rights.
- Every figure that counts records is a way to those records.
- On a phone, four destinations and "More" are always at the bottom. An organization can choose which ones.

### 5.3 Interaction principles

1. **State the present state and the possible actions.** A record page starts with status, holder, attention and next step.
2. **Say why.** A disabled action, a warning, a hold or an empty widget explains itself.
3. **Keep consequential actions with people.** Merge, transfer, approval, hold and close are explicit, named and confirmed.
4. **Prevent double work.** Concurrency conflicts keep what the person typed and offer to reload. Repeating a submission does not create a duplicate where the operation supports it.
5. **Design all states.** Loading, empty, partial, failed, forbidden, switched-off and stale are different and look different.
6. **Do not use colour alone.** Attention uses text and symbols as well.
7. **Prefer short paths.** Calling, messaging and logging are available from lists.

### 5.4 Role-specific experience

| Role | Lands on | Sees first | Rarely needs |
|---|---|---|---|
| Agent | My Day | Overdue and due work, today's viewings | Setup |
| Team leader or manager | Team | Workload, neglected leads, response by arrival time, approvals | Module settings |
| Operations | Operations home | Intake, exceptions, requests, dispatch | Personal sales progress |
| Site administrator | Settings | People, modules, integrations, health | Business records, which this role does not grant |

![My Day for a sales agent, with fictional sample data](assets/screenshots/agent-my-day.webp)

*Figure 1. My Day: work that needs action, sales progress and the schedule of the day. Actual screen, fictional data.*

![Lead page with attention, inquiries, deal and responsibility](assets/screenshots/lead-record.webp)

*Figure 2. A lead page. The blue line shows an offered handover: the sender stays responsible until it is accepted. Actual screen, fictional data.*

### 5.5 Visual and content design

CASMIQ uses CrisGen UI, CrisHub's own component library: shared layout, forms, tables, dialogs and charts with light and dark themes. Organizations can set name, logo and colours, with contrast checks. Text is written in short, plain sentences. Local terms such as "tripping" are supported where users expect them.

### 5.6 Conversational experience

JANE appears beside the work. The side panel suits a quick question. The workspace pane keeps the conversation open while pages change. The full page suits longer work and phones. Three design rules matter most:

- the person sees what context the assistant is using;
- records in the conversation are CASMIQ components with current data;
- a proposed change looks like a proposal and says that nothing has been saved.

![JANE in the workspace pane beside the leads list, scripted replies](assets/screenshots/jane-workspace.webp)

*Figure 3. JANE beside the Leads page. The labels "Scripted demo, no AI" and "Simulated reply" are part of the product. Actual prototype screen, fictional data.*

## 6. Business rules and domain models

### 6.1 Domain model in business terms

```mermaid
flowchart LR
    subgraph Reusable["Reusable operations"]
        CO["Contact<br/>a person or organization"]
        LE["Lead<br/>one inquiry"]
        DE["Deal<br/>one sales opportunity"]
        AS["Assignment<br/>who is responsible"]
        TA["Task<br/>a commitment"]
        AC["Activity<br/>what happened"]
        RQ["Request and approval<br/>an internal decision"]
        DO["Document"]
    end
    subgraph RealEstate["Real estate"]
        PR["Property"]
        IN["Interest"]
        VI["Viewing"]
        RV["Reservation"]
        TR["Transport"]
    end
    CO --> LE --> DE
    AS --> LE & DE
    LE --> TA & AC
    CO --> IN --> PR
    LE --> VI --> PR
    VI --> TR
    DE --> RV --> PR
    RV --> RQ
    DE --> DO
```

Three distinctions prevent much confusion:

- **A contact is not a lead.** One person can make several inquiries.
- **A lead is not a deal.** Inquiries are counted for marketing. Deals are counted for sales. A repeat inquiry must not inflate sales.
- **A property interest is not a reservation.** Interest records a preference. A hold restricts others.

### 6.2 Central business rules

| Rule | Statement | Kind | Capability |
|---|---|---|---|
| BR-01 | A record that can be assigned has one holder at a time: a person or a pool | Reusable | CAS-LEA-03 |
| BR-02 | Responsibility moves when the receiver accepts, not when the sender offers | Reusable | CAS-LEA-03 |
| BR-03 | Lateness changes attention and never ownership | Reusable | CAS-LEA-02 |
| BR-04 | Only customer contact counts as contact | Reusable | CAS-LEA-02 |
| BR-05 | A converted lead and a closed deal are final | Reusable | CAS-LEA-02, CAS-DEA-01 |
| BR-06 | Customers are never merged automatically | Reusable | CAS-CNT-01 |
| BR-07 | An external item creates at most one inquiry | Reusable | CAS-LEA-01 |
| BR-08 | Intake is held, not dropped, when it cannot be completed | Reusable | CAS-LEA-05, CAS-PLT-04 |
| BR-09 | No one approves their own request, publishes their own governed rule or raises their own rights | Reusable, with an explicit policy for a solo owner | CAS-REQ-01, CAS-WFL-01, CAS-ACC-01 |
| BR-10 | A rule cannot message a customer, change an owner or status, or delete | Reusable | CAS-WFL-01 |
| BR-11 | One open hold per property | Real estate | CAS-REA-03 |
| BR-12 | A hold is derived and does not overwrite availability | Real estate | CAS-REA-03 |
| BR-13 | Availability is checked again when a viewing is confirmed | Real estate | CAS-REA-02 |
| BR-14 | A change of a viewing flags its transport | Real estate | CAS-REA-04 |
| BR-15 | A shared report is recalculated for each viewer | Reusable | CAS-RPT-02 |
| BR-16 | An assistant has the intersection of its grant and the person's present rights | Reusable | CAS-AIA-02 |

### 6.3 Solo owner and separation of duties

A single owner cannot obtain a second person's approval. The product does not create a different application for this case. Instead, an **action policy** states whether an action can be done directly, needs a record or needs an approval. The solo owner's policy can allow a direct hold that records itself. A company can require approval for the same action. The policy engine is on the self-service line.

### 6.4 Configuration owned by the customer

Pipeline stages, picklists, routing, pools, request types and approvers, automation rules, business rules, action policies, document templates, reports and dashboards, branding, phone navigation, retention periods and enabled modules.

## 7. Practical use cases

### UC-01 Capture and assign a social media inquiry

| | |
|---|---|
| **Business problem** | An inquiry in a social media inbox is seen by several people or by none |
| **Actors** | Buyer, provider, agent, operations coordinator |
| **Preconditions** | Page and form connected, routing rule for the team |
| **Inputs** | Name, phone, message, form and Page reference |
| **Interaction and system behaviour** | The buyer submits the form. CASMIQ verifies the delivery, records it in the ledger, finds or creates the contact, creates the lead, routes it to an agent of the Page's team and creates a first-response task. The agent opens My Day, calls and logs the call |
| **Outputs** | One lead with one holder, first-response time, complete timeline |
| **Alternative scenarios** | Provider delivers twice: one lead. Form is paused: item is held. No eligible agent: lead goes to the pool |
| **Business value** | Intended: a shorter and measurable time to first reply |
| **Status** | Implemented with a simulated provider. Live acceptance is outstanding |

### UC-02 Hand over a customer before leave

| | |
|---|---|
| **Business problem** | Customers are lost when an agent is away |
| **Actors** | Agent, receiving agent, team leader |
| **Preconditions** | Agent holds the lead |
| **Inputs** | Receiver, reason |
| **Interaction and system behaviour** | The agent offers the lead. It stays with the agent. The receiver reads the history and accepts. Ownership, tasks and notices change together |
| **Outputs** | New holder, history with both people and times |
| **Alternative scenarios** | Declined with a reason. Unanswered: reminder. Receiver absent: delegate is offered |
| **Business value** | Intended: no period without a responsible person |
| **Status** | Implemented |

### UC-03 Arrange a viewing with transport

| | |
|---|---|
| **Business problem** | Viewing, car and unit are arranged in separate chats |
| **Actors** | Agent, dispatcher, manager, client |
| **Preconditions** | Contact and property exist |
| **Inputs** | Property, date, meeting place, passengers |
| **Interaction and system behaviour** | The agent requests a viewing. An authorized person confirms and the system checks availability again. The agent requests transport and the dispatcher assigns a driver and vehicle. After the visit the agent records the outcome |
| **Outputs** | Calendar entry, dispatch, outcome, follow-up |
| **Alternative scenarios** | Property sold meanwhile: confirmation is refused with the reason. Viewing moves: transport is flagged. Client absent: no-show |
| **Business value** | Intended: fewer wasted journeys |
| **Status** | Implemented |

### UC-04 Hold a unit while a buyer decides

| | |
|---|---|
| **Business problem** | Two agents promise the same unit |
| **Actors** | Agent, approver |
| **Preconditions** | Unit available, module enabled |
| **Inputs** | Property, contact, deal, days |
| **Interaction and system behaviour** | The agent requests a hold. The approver decides. The unit shows as on hold for everyone. The hold is converted, released or expires |
| **Outputs** | A hold with an end, notices |
| **Alternative scenarios** | Second request: refused, interest recorded. Solo owner: direct hold under the action policy |
| **Business value** | Intended: no conflicting promises |
| **Status** | Implemented. Direct hold for a solo owner is on the self-service line |

### UC-05 See and correct neglected work

| | |
|---|---|
| **Business problem** | A manager learns too late that customers were not contacted |
| **Actors** | Team leader, agents |
| **Preconditions** | Leads and activities recorded |
| **Inputs** | Period, team |
| **Interaction and system behaviour** | The leader opens the Team page, sees open, overdue and neglected leads per person, opens the list behind a figure, talks with the agent or reassigns |
| **Outputs** | A corrected owner or a new task |
| **Alternative scenarios** | The leader has read access only: the leader asks the manager to reassign |
| **Business value** | Intended: earlier correction |
| **Status** | Implemented |

### UC-06 Build a team report without code

| | |
|---|---|
| **Business problem** | The monthly report is assembled by hand |
| **Actors** | Manager, director |
| **Preconditions** | Report Studio module enabled |
| **Inputs** | Template or blank grid, datasets, filters |
| **Interaction and system behaviour** | The manager starts from a template, changes widgets and filters, saves, shares it with the team and keeps a snapshot for the month |
| **Outputs** | A live report and a fixed snapshot |
| **Alternative scenarios** | A viewer without access to a dataset sees an explained empty widget |
| **Business value** | Intended: one definition, less manual work |
| **Status** | Implemented in the application |

### UC-07 Ask JANE what to do and create a follow-up

| | |
|---|---|
| **Business problem** | Finding the right page and form takes time during a busy day |
| **Actors** | Agent, JANE |
| **Preconditions** | Assistant enabled, person connected |
| **Inputs** | "What should I focus on today?", "Create a follow-up task" |
| **Interaction and system behaviour** | JANE names the My Day presentation and CASMIQ shows it with current data. For the task JANE prepares values, the person reviews them in the normal form and saves |
| **Outputs** | An answer with live records, one task saved by the person |
| **Alternative scenarios** | Unsupported question: JANE says so and shows what it can do. Ambiguous customer: the field stays open. Runtime unavailable: a clear message |
| **Business value** | Intended: fewer steps, no loss of control |
| **Status** | Demonstrable with scripted replies. Live answers are in development |

### UC-08 Find properties for a customer

| | |
|---|---|
| **Business problem** | Matching depends on what one agent remembers |
| **Actors** | Agent, optionally JANE |
| **Preconditions** | Structured requirements and property attributes (do not exist yet) |
| **Inputs** | "Townhouse in Cavite, up to a stated budget, three bedrooms, ready for occupancy" |
| **Interaction and system behaviour** | Proposed: the sentence becomes query filters, the agent confirms them, unavailable units are excluded, AI analyzes the remaining units and recommends with reasons, the agent selects and invites the customer to a viewing |
| **Outputs** | Proposed: a formatted, presentable recommendation with reasons |
| **Alternative scenarios** | Proposed: nothing fits, near-misses are shown with the failing condition |
| **Business value** | Intended: broader and more consistent use of the inventory |
| **Status** | Conceptual. Today the agent searches properties by text and availability and records interests |

### UC-09 Start with CASMIQ as an independent agent

| | |
|---|---|
| **Business problem** | A solo agent cannot run a software project |
| **Actors** | Agent, operator |
| **Preconditions** | Public access enabled |
| **Inputs** | Sign-up details, business type, features |
| **Interaction and system behaviour** | The agent explores the read-only demonstration, requests a workspace, confirms the email address, receives an activation link after the operator has provisioned the installation, and follows a first-steps checklist |
| **Outputs** | An own workspace |
| **Alternative scenarios** | Not verified: no workspace. Trial ended: read-only, data kept |
| **Business value** | Intended: a short time to first value |
| **Status** | In development on the self-service line. Plans and prices are not decided |

## 8. Acceptance scenarios that apply to every capability

| Scenario | Expected result |
|---|---|
| Normal completion | The result, the history and the figures agree |
| Ambiguous input | The system asks or marks the field. It does not guess |
| Missing data | A message at the field, and nothing half-saved |
| Unauthorized action | Refusal on the server without disclosure of the record |
| Cancellation | No change, or a recorded cancelled state |
| Retry | No second effect |
| Concurrent change | One succeeds, the other receives a conflict and keeps its input |
| Dependency unavailable | The main record remains valid, the side effect is retried and visible |
| Audit review | Who, what, when and through which channel can be determined |

A conceptual scenario is not evidence. Results of actual runs are recorded in [document 06](06-READINESS-AND-VALIDATION.md).

## 9. Open questions

| # | Question | Affected capabilities |
|---|---|---|
| Q6 | What are the response-time target and the follow-up cadence of a customer organization? | CAS-LEA-02, CAS-ENG-02 |
| Q7 | Which event counts as a conversion, and how are group viewings counted? | CAS-RPT-01 |
| Q8 | Should a development project be an entity with its own page and inventory? | CAS-REA-01, CAS-LEA-06, CAS-MAT-02 |
| Q9 | Which structured requirement profile do agents accept as practical to maintain? | CAS-MAT-02 |
| Q10 | Which organizations and roles may use JANE first? | CAS-AIA-02 |
| Q11 | Which languages must the interface and the assistant support at launch? | CAS-WSP-01, CAS-AIA-01 |

---

[CASMIQ documentation index](README.md) · Previous: [Purpose and vision](01-PURPOSE-AND-VISION.md) · Next: [Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md)
