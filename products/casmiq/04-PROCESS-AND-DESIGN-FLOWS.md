# 04. CASMIQ: Process and design flows

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.1 (owner decisions of December 25, 2026 on JANE's audience and intelligent matching) |
| **Revision date** | December 25, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | Business flows implemented. AI flows prototype or in development. Workflow Studio, generated analytics and matching flows proposed |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)) |
| **Evidence** | Domain services, state rules, assistant contract and automated tests |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [Executive input-process-output view](#1-executive-input-process-output-view)
2. [Customer lifecycle](#2-customer-lifecycle)
3. [Operational flows](#3-operational-flows)
4. [User interaction flows by role](#4-user-interaction-flows-by-role)
5. [Data flows](#5-data-flows)
6. [AI interaction flows](#6-ai-interaction-flows)
7. [Workflow execution flows](#7-workflow-execution-flows)
8. [Reporting and analytics flows](#8-reporting-and-analytics-flows)
9. [Intelligent matching flows](#9-intelligent-matching-flows)
10. [State models](#10-state-models)
11. [End-to-end integrated scenarios](#11-end-to-end-integrated-scenarios)
12. [Open questions](#12-open-questions)

**Reading the diagrams.** A solid line is implemented behaviour. A dotted line is developing or proposed behaviour, or a return path that is explained in its label. Each major flow has a table with the same twelve aspects.

## 1. Executive input-process-output view

```mermaid
flowchart TB
    subgraph Inputs
        I1["Customer inquiries"]
        I2["Property and price facts"]
        I3["People, teams, rules"]
        I4["Staff actions"]
    end
    subgraph Processing
        P1["Validate and identify"] --> P2["Assign one holder"]
        P2 --> P3["Work: contact, tasks,<br/>viewings, deals, requests"]
        P3 --> P4["Apply rules,<br/>record audit and events"]
    end
    subgraph Outputs
        O1["Next action for each person"]
        O2["Customer history"]
        O3["Won or lost deals"]
        O4["Documents and reports"]
        O5["Signed events for other systems"]
    end
    I1 & I2 & I3 & I4 --> P1
    P4 --> O1 & O2 & O3 & O4 & O5
    O1 -. "people act" .-> I4
```

## 2. Customer lifecycle

The terms below are those of the application. "Tripping" is the local word for a property viewing.

```mermaid
flowchart TB
    A["Inquiry<br/>arrives"] --> B["Lead: new"]
    B --> C["Lead: contacted"]
    C --> D["Lead: qualified"]
    D --> E["Lead: converted<br/>and deal opened"]
    E --> F["Viewing"]
    F --> G["Reservation<br/>(optional)"]
    G --> H["Proposal and decision"]
    H --> I["Won"]
    H --> J["Lost, with reason"]
    B & C & D -.-> K["Disqualified, with reason"]
    K -. "reopened by a manager" .-> C
    I --> L["Customer history remains.<br/>A new inquiry is a new lead"]
```

A viewing can also take place before conversion, because a customer often wants to see a property before a deal is opened.

| Aspect | Customer lifecycle |
|---|---|
| **Purpose** | Take a customer from first contact to a decision without losing responsibility |
| **Trigger** | An inquiry |
| **Actors** | Customer, agent, manager, operations |
| **Inputs** | Identity, need, property interest |
| **Preconditions** | Source enabled, team and holder rules configured |
| **Processing steps** | Capture, assign, contact, qualify, convert, show, hold, propose, close |
| **Decisions** | Duplicate? Eligible holder? Qualified? Hold needed? Won or lost? |
| **Outputs** | A closed deal or a reasoned end, complete history |
| **Alternative paths** | Return to a pool, handover, repeat inquiry linked to an open deal |
| **Error conditions** | No contact method, property unavailable, conflict of versions |
| **Business value** | Intended: continuity and measurable conversion |
| **Implementation status** | Implemented (CAS-LEA-01 to 04, CAS-DEA-01, CAS-REA-02, CAS-REA-03) |

**After the sale** (post-sale service, referral programmes, property management) is outside the present application.

## 3. Operational flows

### 3.1 Inquiry intake and assignment

```mermaid
flowchart TD
    S(["Inquiry arrives"]) --> V{"Authentic and valid?"}
    V -- no --> RJ["Refuse and record reason"]
    V -- yes --> R{"External reference<br/>already known?"}
    R -- yes --> SM["Return the existing lead"]
    R -- no --> H{"Intake allowed now?"}
    H -- "no, source paused or<br/>workspace suspended" --> HO["Hold with reason"]
    HO -. "released later" .-> C
    H -- yes --> C{"Contact found by exact<br/>phone or email?"}
    C -- "one match" --> UC["Use this contact"]
    C -- none --> NC["Create contact"]
    C -- "several people" --> ND["Create contact and<br/>show possible duplicates"]
    UC & NC & ND --> RU{"Routing rule matches?"}
    RU -- yes --> EL{"Eligible person?"}
    EL -- yes --> PE["Assign to person"]
    EL -- no --> PO["Place in pool"]
    RU -- no --> PO
    PE & PO --> TX["Save lead, history,<br/>audit and event together"]
    TX --> FT["First-response task<br/>and notification"]
    FT --> E(["Visible in lists and My Day"])
```

| Aspect | Intake and assignment |
|---|---|
| **Purpose** | One inquiry, one lead, one holder |
| **Trigger** | Form, provider event, import row, connector message or manual entry |
| **Actors** | Source, system, operations coordinator |
| **Inputs** | Contact details, message, source references |
| **Preconditions** | Enabled source |
| **Processing steps** | Verify, deduplicate, hold or continue, identify, create, route, store, notify |
| **Decisions** | Authentic, known, allowed, contact match, rule, eligibility |
| **Outputs** | Lead, contact, holder or pool, task |
| **Alternative paths** | Held item, existing lead, fallback pool |
| **Error conditions** | Invalid signature, missing contact method, provider unavailable |
| **Business value** | Intended: no silent loss and no double work |
| **Implementation status** | Implemented. Provider part is tested with a simulation (CAS-LEA-05) |

### 3.2 Claim and handover

```mermaid
sequenceDiagram
    autonumber
    actor A as Agent A
    actor B as Agent B
    participant S as Assignment service
    participant D as Database
    par Two people claim
        A->>S: Claim lead from pool
    and
        B->>S: Claim the same lead
    end
    S->>D: Lock assignment
    S-->>A: You are responsible
    S-->>B: Conflict, already claimed by A
    Note over A,B: Later, A goes on leave
    A->>S: Offer to B with reason
    S-->>A: Offered. You stay responsible
    S-->>B: Notification
    alt B accepts
        B->>S: Accept
        S->>D: Change holder, history, audit, event
        S-->>A: B is responsible now
    else B declines
        B->>S: Decline with reason
        S-->>A: You remain responsible
    else No answer
        S-->>B: Reminder
        Note over A: Remains responsible
    end
```

| Aspect | Claim and handover |
|---|---|
| **Purpose** | Move responsibility without a gap |
| **Trigger** | A free lead, an absence, a workload decision |
| **Actors** | Agents, manager, system |
| **Inputs** | Lead, receiver, reason, version |
| **Preconditions** | Lead open, receiver eligible |
| **Processing steps** | Lock, check, change, record, notify |
| **Decisions** | Free? Eligible? Accepted? |
| **Outputs** | Holder, history |
| **Alternative paths** | Decline, withdraw, delegate, manager reassignment, team transfer |
| **Error conditions** | Already claimed, already answered, stale version |
| **Business value** | Intended: clear accountability |
| **Implementation status** | Implemented (CAS-LEA-03) |

### 3.3 Attention and follow-up

```mermaid
flowchart TD
    L["Open lead is read"] --> O{"Has a person<br/>as holder?"}
    O -- no --> A1["Act: no owner<br/>or in pool"]
    O -- yes --> T{"Overdue task?"}
    T -- yes --> A2["Act: overdue task"]
    T -- no --> N{"Customer ever<br/>contacted?"}
    N -- no --> A3["Act or watch:<br/>never contacted"]
    N -- yes --> R{"Last contact older<br/>than the interval?"}
    R -- yes --> A4["Act: no recent contact"]
    R -- "approaching" --> W["Watch"]
    R -- no --> K["OK"]
    A1 & A2 & A3 & A4 & W & K --> Z["Level and reasons used by<br/>lists, My Day, team view, reports"]
```

The diagram simplifies the evaluation: a lead can have several reasons at the same time. The result is not stored.

| Aspect | Attention and follow-up |
|---|---|
| **Purpose** | Show what needs action and why |
| **Trigger** | A page, list or report is read |
| **Actors** | Agent, team leader |
| **Inputs** | Holder, tasks, contact history, configured interval |
| **Preconditions** | Lead open |
| **Processing steps** | Evaluate reasons, choose level, present, act, log contact |
| **Decisions** | See diagram |
| **Outputs** | Ordered work, team figures |
| **Alternative paths** | Escalation when enabled, reassignment by a manager |
| **Error conditions** | A contact that was not logged keeps the warning |
| **Business value** | Intended: fewer forgotten customers |
| **Implementation status** | Implemented (CAS-LEA-02, CAS-ENG-02). The interval is a default |

### 3.4 Viewing with transport

```mermaid
sequenceDiagram
    autonumber
    actor AG as Agent
    actor AP as Authorized person
    actor DI as Dispatcher
    participant V as Viewings
    participant P as Properties
    participant T as Transport
    AG->>V: Request viewing for contact and property
    V->>P: Is it available?
    P-->>V: Yes
    V-->>AG: Requested
    AP->>V: Confirm
    V->>P: Lock and check again
    alt Still available and agent present
        V-->>AG: Scheduled, in calendar
        AG->>T: Request pickup
        DI->>T: Assign driver and vehicle
        T-->>AG: Confirmed
        AG->>V: Record attendance and outcome
        V-->>AG: Follow-up task proposed or created
    else No longer possible
        V-->>AP: Refused with reason
        AP-->>AG: Choose another property or time
    end
    opt Viewing is moved after dispatch
        V-->>T: Changed
        T-->>DI: Flag: viewing changed
    end
```

| Aspect | Viewing with transport |
|---|---|
| **Purpose** | A visit with the right person, place, unit and car |
| **Trigger** | A customer wants to see a property |
| **Actors** | Agent, authorized person, dispatcher, customer |
| **Inputs** | Contact, property, time, place, passengers |
| **Preconditions** | Records exist, agent present |
| **Processing steps** | Request, check, confirm, dispatch, remind, visit, outcome |
| **Decisions** | Available? Present? Vehicle free? Attended? |
| **Outputs** | Outcome, follow-up, statistics |
| **Alternative paths** | Reschedule, cancel, own arrival, no-show |
| **Error conditions** | Unit sold, overlap, capacity |
| **Business value** | Intended: fewer wasted trips |
| **Implementation status** | Implemented (CAS-REA-02, CAS-REA-04) |

### 3.5 Reservation

```mermaid
flowchart TD
    Q["Agent requests a hold"] --> A{"Property available and<br/>no other open hold?"}
    A -- no --> I["Refuse. Offer to record interest"]
    A -- yes --> P{"Organization's policy"}
    P -- "approval needed" --> D{"Another authorized<br/>person decides"}
    P -- "direct allowed" --> H["Hold active, with reason"]
    D -- reject --> R["Rejected, with reason"]
    D -- approve --> H
    H --> X{"What happens first?"}
    X -- "customer decides" --> C["Converted"]
    X -- "agent releases" --> F["Released"]
    X -- "time ends" --> E["Expired by the system"]
    F & E --> N["Interested agents are informed"]
```

| Aspect | Reservation |
|---|---|
| **Purpose** | Prevent conflicting promises |
| **Trigger** | A customer needs time to decide |
| **Actors** | Agent, approver, system |
| **Inputs** | Property, contact, deal, duration |
| **Preconditions** | Module enabled, unit available |
| **Processing steps** | Check, apply policy, decide, activate, end |
| **Decisions** | Available? Direct or approval? Result? |
| **Outputs** | Hold with end, decision history |
| **Alternative paths** | Rejection, release, expiry, interest instead of hold |
| **Error conditions** | Second open hold, self-approval, duration above maximum |
| **Business value** | Intended: trust between agents |
| **Implementation status** | Implemented (CAS-REA-03). The direct policy is on the self-service line |

### 3.6 Internal request

```mermaid
flowchart LR
    A["Employee submits<br/>typed request"] --> B{"Step approver<br/>available?"}
    B -- no --> C["Delegate or<br/>escalation"]
    B -- yes --> D{"Decision"}
    C --> D
    D -- "return" --> E["Employee corrects"]
    E --> A
    D -- reject --> F["Rejected, with reason"]
    D -- approve --> G{"More steps?"}
    G -- yes --> B
    G -- no --> H["Fulfilment by the<br/>responsible unit"]
    H --> I["Completed"]
```

| Aspect | Internal request |
|---|---|
| **Purpose** | Replace informal permission with a recorded decision |
| **Trigger** | A need for a resource, information or permission |
| **Actors** | Requester, approvers, fulfilling unit |
| **Inputs** | Form values, needed-by date |
| **Preconditions** | Published type, eligible approver |
| **Processing steps** | Submit, decide one to five steps, fulfil, complete |
| **Decisions** | Per step: approve, return, reject |
| **Outputs** | Decision history, fulfilled need |
| **Alternative paths** | Delegation, escalation, cancellation |
| **Error conditions** | No approver, self-approval |
| **Business value** | Intended: transparency and speed |
| **Implementation status** | Implemented (CAS-REQ-01) |

### 3.7 Deal progression

```mermaid
flowchart LR
    N["New"] --> Q["Qualification"] --> V["Viewing"] --> R["Reservation"] --> P["Proposal or offer"] --> D["Decision"]
    D --> W["Won"]
    N & Q & V & R & P & D -.-> L["Lost, with reason"]
```

Stages are configuration and are only defaults here. A deal can move forward or back. Won and lost are outcomes and not stages, so a report can tell in which stage a deal was lost.

## 4. User interaction flows by role

### 4.1 Agent

```mermaid
flowchart TD
    A["Sign in"] --> B["My Day"]
    B --> C{"Something overdue?"}
    C -- yes --> D["Open lead"]
    D --> E["Call or message"]
    E --> F["Log the contact"]
    F --> G{"Interested?"}
    G -- yes --> H["Qualify, plan viewing"]
    G -- "not now" --> I["Set next task"]
    G -- no --> J["Disqualify with reason"]
    C -- no --> K["Today's viewings"]
    K --> L["Record outcome"]
    H & I & J & L --> M["Weekly update in My Reports"]
```

**Decision points:** whom to contact first (supported by reasons), whether to convert, whether to ask for help. **Alternative:** the same work from a phone through the bottom bar.

### 4.2 Team leader and manager

```mermaid
flowchart TD
    A["Team page"] --> B{"Neglected or<br/>unassigned work?"}
    B -- yes --> C["Open the list behind the figure"]
    C --> D{"Who should act?"}
    D -- "current holder" --> E["Remind or coach"]
    D -- "another person" --> F["Reassign or transfer"]
    B -- no --> G["Approvals"]
    G --> H{"Enough information?"}
    H -- yes --> I["Approve or reject"]
    H -- no --> J["Return with question"]
    I --> K["Review results and forecast"]
```

**Decision points:** cause of neglect, right to reassign (a team leader may only read), approval on merit.

### 4.3 Operations coordinator

```mermaid
flowchart TD
    A["Operations home"] --> B["Synchronization ledger"]
    B --> C{"Held or failed items?"}
    C -- "mapping missing" --> D["Correct field or project mapping"]
    C -- "Page not connected" --> E["Ask the Page owner to reconnect"]
    C -- none --> F["Transport requests"]
    D --> G["Release held items"]
    F --> H["Assign vehicle and driver"]
    H --> I["Requests in fulfilment"]
```

### 4.4 Site administrator

```mermaid
flowchart TD
    A["Settings"] --> B["Company, branding, time zone"]
    B --> C["Teams and people"]
    C --> D["Roles, with second factor<br/>for administrators"]
    D --> E["Modules and their dependencies"]
    E --> F["Pipeline stages and lists"]
    F --> G["Integrations with test and health"]
    G --> H["System status"]
```

### 4.5 Privacy officer

```mermaid
flowchart LR
    A["Request registered"] --> B["Find the person"]
    B --> C{"Kind of request"}
    C -- access --> D["Create export"]
    C -- erase --> E["Preview of affected records"]
    E --> F{"Reason to keep?"}
    F -- yes --> G["Anonymize or refuse<br/>with reason"]
    F -- no --> H["Erase"]
    D & G & H --> I["Completion and evidence"]
```

### 4.6 Visitor and new customer (self-service line)

```mermaid
flowchart TB
    A["Public site"] --> B["Choose example company<br/>and view"]
    B --> C["Read-only demonstration"]
    C --> D["Request a workspace"]
    D --> E["Confirm email address"]
    E --> F["Operator provisions<br/>an own installation"]
    F --> G["Activation link"]
    G --> H["First-steps checklist"]
    H --> I["First lead captured"]
```

Status: in development (CAS-PLT-05). The step from E to F is performed by a person.

## 5. Data flows

### 5.1 Data movement overview

```mermaid
flowchart LR
    U["User"] -- "command" --> API["API"]
    PR["Provider"] -- "signed event" --> WH["Intake store"]
    WH --> JOB["Background job"]
    JOB -- "read detail" --> PR
    API & JOB --> DS["Domain service"]
    DS -- "one transaction" --> DB[("Records, audit, events")]
    DB --> LST["Lists, search, reports"]
    LST --> U
    DB -- "event" --> WB["Webhook delivery"]
    WB -- "signed, allow-listed" --> EXT["Customer's other system"]
    DB -- "authorized export" --> FILE["Time-limited file"]
    API -. "delegated read" .- RT["Assistant runtime"]
```

### 5.2 What crosses the installation boundary

| Flow | Personal data? | Control | State |
|---|---|---|---|
| Provider to CASMIQ | Yes | Signature, purpose, retention of raw payload | Built, simulated |
| CASMIQ to email | Limited | Template without unnecessary detail | Built |
| CASMIQ to webhook receiver | Identifiers, chosen events | Administrator, signature, allow-list | Built, off by default |
| CASMIQ to calendar | No client names | Fixed rule | Test mode |
| CASMIQ to file | As selected | Permission, approval, expiry | Built |
| CASMIQ to assistant runtime | What the person may read and the question needs | Consent, grant, small pages, audit | In development, synthetic data only |

### 5.3 Correction and erasure

A correction changes the current value and keeps the history of who changed it. Erasure is collected from every module by a contract, including modules that are switched off. Copies in backups follow the backup's own retention, which must be set for each installation.

## 6. AI interaction flows

> The interface is a prototype with scripted replies. The live path is in development and has been tested only with a simulated runtime. No customer data is used. The steps inside the engine are described in the [MJETHRO-AI flows](../mjethro-ai/04-PROCESS-AND-DESIGN-FLOWS.md).

### 6.1 Question and answer with live records

```mermaid
sequenceDiagram
    autonumber
    actor P as Person
    participant J as JANE interface
    participant C as CASMIQ broker
    participant M as MJETHRO-AI
    participant A as CASMIQ API
    P->>J: What should I focus on today?
    J->>C: Message, page reference
    C->>C: Enabled, connected, within limits?
    C->>C: Create short-lived grant
    C->>M: Signed turn with grant
    M->>A: Who am I acting for, what may be read?
    A-->>M: Person, organization, readable capabilities
    M->>A: Read My Day
    A->>A: Grant, list, live permission, scope
    A-->>M: Only what is needed
    M-->>C: Text and the presentation "My Day"
    C->>C: Validate reply, end grant, audit
    C-->>J: Reply
    J->>A: Load My Day with the person's session
    A-->>J: Current records
    J-->>P: Text and live card
```

The records in the card come from step "Load My Day", not from the model's text.

### 6.2 Preparing a change

```mermaid
sequenceDiagram
    autonumber
    actor P as Person
    participant J as JANE interface
    participant M as Assistant runtime
    participant F as CASMIQ form
    participant S as Domain service
    P->>J: Remind me to call this customer tomorrow
    J->>M: Question through the broker
    M-->>J: Proposal: task, title, due day, lead
    J-->>P: Shows proposal. Nothing has been saved
    alt Person reviews
        P->>F: Open form with values
        P->>F: Correct and save
        F->>S: Normal command by the person
        S-->>P: Task created
    else Person dismisses
        P->>J: Dismiss
        J-->>P: Nothing was changed
    end
```

### 6.3 Clarification, refusal and failure

```mermaid
flowchart TD
    Q["Request"] --> U{"Understood?"}
    U -- no --> CL["Ask one question"]
    CL --> Q
    U -- yes --> CP{"Capability integrated<br/>and permitted?"}
    CP -- no --> NO["Say so, name what is possible"]
    CP -- yes --> AM{"Records unique?"}
    AM -- no --> CH["Show the candidates that<br/>the person may see"]
    CH --> Q
    AM -- yes --> KD{"Read or change?"}
    KD -- read --> RD["Read and present"]
    KD -- change --> RK{"Risk class allowed<br/>as a proposal?"}
    RK -- no --> PG["Point to the page<br/>where the person can do it"]
    RK -- yes --> PP["Proposal"]
    RD & PP --> ER{"Runtime or read failed?"}
    ER -- yes --> MS["Clear message.<br/>CASMIQ continues to work"]
    ER -- no --> DN["Answer"]
```

| Aspect | AI interaction |
|---|---|
| **Purpose** | Reach authorized functions and information by conversation |
| **Trigger** | A message from a person |
| **Actors** | Person, JANE, MJETHRO-AI, CASMIQ |
| **Inputs** | Message, page or record reference, live permissions |
| **Preconditions** | Enabled for installation, organization and role. Consent given |
| **Processing steps** | Check, grant, understand, read, compose, validate, present |
| **Decisions** | Understood? Permitted? Unique? Read or change? |
| **Outputs** | Text, live components, proposals, audit |
| **Alternative paths** | Clarify, decline, point to a page, cancel |
| **Error conditions** | Limit, timeout, invalid reply, lost permission, unknown conversation |
| **Business value** | Intended: less searching, especially on a phone |
| **Implementation status** | Interface: prototype. Broker and grant: in development. Engine connection: in development, simulated on both sides (CAS-AIA-01, 02, 04) |

### 6.4 Conversational follow-up

A useful conversation remembers its subject ("and the ones from last week?"). The engine keeps conversation state and CASMIQ supplies the present page as context. In the present design a conversation ends when the runtime restarts. Durable history needs a decision about retention and access first.

## 7. Workflow execution flows

### 7.1 Built-in rule: authoring

```mermaid
flowchart LR
    D["Draft"] --> R["In review"]
    R -- "changes needed" --> D
    R -- rejected --> X["Rejected"]
    R -- approved --> A["Approved"]
    A --> P["Published<br/>by a second person where required"]
    P --> S["Superseded by a new version"]
    S -. "rollback" .-> P
```

### 7.2 Built-in rule: execution

```mermaid
sequenceDiagram
    autonumber
    participant B as Business transaction
    participant O as Outbox
    participant R as Rule runner
    participant S as Domain service
    participant H as Run history
    B->>O: Lead created (stored with the lead)
    R->>O: Read new events
    R->>R: Which published rules listen?
    R->>R: Already run for this event? Within limits? Owner has access?
    alt Conditions match
        R->>S: Create task for the person responsible
        S-->>R: Task
        R->>H: Matched, with task reference
    else Conditions do not match
        R->>H: Skipped, with reason
    else Action fails
        R->>H: Failed, with a shortened error
    end
```

| Aspect | Rule execution |
|---|---|
| **Purpose** | Reliable internal reactions |
| **Trigger** | A stored business event |
| **Actors** | System, rule owner |
| **Inputs** | Event, rule version |
| **Preconditions** | Published and enabled |
| **Processing steps** | Select, guard, evaluate, act, record |
| **Decisions** | Seen before? Limits? Conditions? |
| **Outputs** | Task, notice, note or enrolment, and a history entry |
| **Alternative paths** | Skip, stop at limit, disable |
| **Error conditions** | Record no longer accessible, invalid target |
| **Business value** | Intended: consistent follow-up without manual reminders |
| **Implementation status** | Implemented (CAS-WFL-01) |

![Automation rule with version and run history](assets/screenshots/automation-rule.webp)

*Figure 1. A built-in rule with its version and run history. Actual screen, fictional data.*

### 7.3 Proposed long-running process with Workflow Studio

```mermaid
flowchart TD
    E["Event: qualified lead<br/>without viewing"] -.-> P1["Start process instance"]
    P1 -.-> H1["Human step in CASMIQ:<br/>agent proposes dates"]
    H1 -.-> W1{"Answer within<br/>two working days?"}
    W1 -. no .-> ES["Escalate to team leader"]
    ES -.-> H1
    W1 -. yes .-> C1["Command: request viewing"]
    C1 -.-> G1{"CASMIQ accepts?"}
    G1 -. "no, unit unavailable" .-> H1
    G1 -. yes .-> PAR["In parallel:<br/>transport and reminder"]
    PAR -.-> W2["Wait for the outcome"]
    W2 -.-> END["End, with process metrics"]
```

Status: planned (CAS-WFL-02). The example shows the four properties that the built-in rules do not have: waiting, human steps, branching and parallel work. The time limit in the diagram is an illustration.

## 8. Reporting and analytics flows

### 8.1 Report creation and viewing (existing)

```mermaid
sequenceDiagram
    autonumber
    actor A as Author
    actor V as Viewer
    participant R as Report Studio in CASMIQ
    participant G as Dataset registry
    participant D as Calculation
    A->>R: Template or blank report
    A->>R: Choose dataset, measure, grouping
    R->>G: Known and permitted for the author?
    G-->>R: Yes
    A->>R: Save and share live report
    V->>R: Open report
    R->>G: Permitted for the viewer?
    loop Each widget
        G->>D: Calculate within the viewer's scope
        D-->>R: Figures or an explained refusal
    end
    R-->>V: Report with the viewer's own figures
    opt Fixed record needed
        A->>R: Take snapshot
        R-->>A: Marked, unchanging copy
    end
```

### 8.2 Drill-down

```mermaid
flowchart LR
    F["Figure: 8 neglected leads"] --> Q["Same definition,<br/>same scope, as a list"]
    Q --> R["8 records"]
    R --> A["Open one and act"]
    A --> F
```

### 8.3 Generative analytics (proposed)

```mermaid
flowchart TD
    Q["Which sources gave us viewings last quarter?"] -.-> U["Understand the question"]
    U -.-> D["Propose report definition"]
    D -.-> V{"Valid and permitted<br/>datasets?"}
    V -. no .-> X["Explain what is missing"]
    V -. yes .-> S["Show definition: period,<br/>measure, grouping"]
    S -.-> C["CASMIQ calculates"]
    C -.-> R["Rendered report"]
    R -.-> N["Drafted interpretation"]
    N -.-> K{"Every statement refers<br/>to a shown figure?"}
    K -. no .-> N
    K -. yes .-> L["Labelled narrative next to the figures"]
```

| Aspect | Reporting |
|---|---|
| **Purpose** | Shared facts for decisions |
| **Trigger** | A person opens or builds a report |
| **Actors** | Author, viewer, assistant (proposed) |
| **Inputs** | Definition, period, scope |
| **Preconditions** | Dataset available and permitted |
| **Processing steps** | Validate, authorize, calculate, render, share or export |
| **Decisions** | Permitted? Live or snapshot? |
| **Outputs** | Report, list, file, snapshot |
| **Alternative paths** | Explained empty widget, template |
| **Error conditions** | Unknown field, row limit, disabled module |
| **Business value** | Intended: less manual assembly and fewer disputes about figures |
| **Implementation status** | 8.1 and 8.2 implemented (CAS-RPT-01, 02). 8.3 planned (CAS-RPT-04) |

## 9. Intelligent matching flows

> Conceptual. Nothing in this section is implemented except the recording of interests and qualification facts.

### 9.1 Today, without matching

```mermaid
flowchart TB
    A["Agent asks for budget,<br/>area, timing, financing"] --> B["Records qualification facts"]
    B --> C["Searches properties by<br/>text and availability"]
    C --> D["Judges from experience"]
    D --> E["Records interest or<br/>requests viewing"]
```

### 9.2 Proposed matching

```mermaid
flowchart TD
    N["Customer's need in words or form"] -.-> R["Create query filters"]
    R -.-> CF{"Confirmed by agent?"}
    CF -. no .-> R
    CF -. yes .-> H["Run authorized query:<br/>leaves out unavailable,<br/>above ceiling, wrong type"]
    H -.-> Z{"Anything left?"}
    Z -. no .-> M["Near-misses with<br/>the failing condition"]
    Z -. yes .-> S["AI analyzes the results"]
    S -.-> E["Formatted recommendation:<br/>reasons, mismatches, unknowns"]
    E -.-> D{"Agent's decision"}
    D -. shortlist .-> V["Invite to viewing"]
    D -. "reject with reason" .-> F["Feedback"]
    V -.-> O["Outcome"]
    O & F -.-> T["Evaluation"]
```

| Aspect | Proposed matching |
|---|---|
| **Purpose** | Use the complete inventory for each customer |
| **Trigger** | New or changed requirement, new or changed property |
| **Actors** | Agent, optionally JANE |
| **Inputs** | Requirement profile, property attributes, availability |
| **Preconditions** | Structured and sufficiently complete data |
| **Processing steps** | Create filters, confirm, query, analyze with AI, recommend, decide, collect feedback |
| **Decisions** | Confirmed? Eligible? Shortlist? |
| **Outputs** | Formatted, presentable recommendation with reasons, shortlist, feedback |
| **Alternative paths** | Near-misses, reverse matching from property to customers |
| **Error conditions** | Conflicting constraints, missing facts, availability changed after display, AI unavailable |
| **Business value** | Intended: better first proposals |
| **Implementation status** | Conceptual (CAS-MAT-02) |

## 10. State models

### 10.1 Lead

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted: customer contact
    New --> Qualified
    Contacted --> Qualified: need confirmed
    New --> Disqualified: reason
    Contacted --> Disqualified: reason
    Qualified --> Disqualified: reason
    Disqualified --> Contacted: reopened by a manager
    Qualified --> Converted: deal opened or linked
    Converted --> [*]
```

The diagram shows the usual path. An open lead can also be moved directly between new, contacted and qualified. A lead becomes converted only through the conversion function, which creates or links the deal in the same step.

### 10.2 Handover offer

```mermaid
stateDiagram-v2
    [*] --> Offered
    Offered --> Accepted: receiver
    Offered --> Declined: receiver, reason
    Offered --> Cancelled: withdrawn, or the record was closed
    Accepted --> [*]
    Declined --> [*]
    Cancelled --> [*]
```

### 10.3 Viewing

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Scheduled: confirmed
    Requested --> Cancelled
    Scheduled --> Scheduled: rescheduled
    Scheduled --> Completed: outcome recorded
    Scheduled --> NoShow: customer absent
    Scheduled --> Cancelled
    Completed --> [*]
    NoShow --> [*]
    Cancelled --> [*]
```

### 10.4 Reservation

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Approved
    Requested --> Rejected
    Requested --> Cancelled
    Approved --> Converted: sale continues
    Approved --> Released: given up
    Approved --> Expired: time ended
    Converted --> [*]
    Released --> [*]
    Expired --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

### 10.5 Internal request

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Submitted --> UnderReview
    UnderReview --> Returned: correction needed
    Returned --> Submitted
    UnderReview --> Rejected
    UnderReview --> Approved: last step
    Approved --> InFulfilment
    InFulfilment --> Completed
    Draft --> Cancelled
    Submitted --> Cancelled: requester or request manager
    Completed --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

### 10.6 Synchronized inquiry

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Held: source paused or not ready
    Held --> Queued: released
    Queued --> Imported
    Queued --> Duplicate: already known
    Queued --> Excluded: form not selected
    Held --> Discarded: decision by a person
    Imported --> Erased: privacy request
```

The state diagrams show the main transitions. Permission and version checks apply to each.

## 11. End-to-end integrated scenarios

### 11.1 Scenario A: from social media inquiry to viewing

| Stage | What happens | Status |
|---|---|---|
| 1 | A buyer submits a lead form | Implemented, simulated provider |
| 2 | CASMIQ verifies, records and creates lead and contact | Implemented |
| 3 | A rule for the Page's team assigns an agent | Implemented |
| 4 | A built-in rule or the first-response function creates a task | Implemented |
| 5 | JANE tells the agent in the morning what matters | **Prototype** with scripted replies |
| 6 | The agent calls, logs and qualifies | Implemented |
| 7 | A matching function proposes three units with reasons | **Conceptual** |
| 8 | The agent requests a viewing and transport | Implemented |
| 9 | A Workflow Studio process watches reminders and escalation | **Planned** (reminders exist without it) |
| 10 | The manager sees first response and outcome in a report | Implemented |
| 11 | A generated narrative explains the week | **Planned** |

```mermaid
flowchart LR
    A["Inquiry"] --> B["Lead and holder"] --> C["First response"]
    C --> D["Qualification"] --> F["Viewing and transport"] --> G["Outcome"] --> H["Report"]
    J["JANE briefing"] -.-> C
    M["Matching"] -.-> F
    W["Workflow Studio"] -.-> F
    N["Generated narrative"] -.-> H
```

### 11.2 Scenario B: one buyer, several inquiries, one sale

1. A buyer asks about two projects through two forms and calls the office a week later. *Implemented. Project attribution is on the self-service line.*
2. Three leads belong to one contact. The agent sees all the inquiries that the agent's rights allow. *Self-service line.*
3. The first inquiry becomes a deal. The others are linked to it or are closed with a reason. *Implemented.*
4. Marketing counts three inquiries and one customer. Sales counts one deal. *Counts of unique customers: self-service line.*

### 11.3 Scenario C: an agent leaves the organization

1. The administrator starts the removal and CASMIQ lists open work. *Implemented.*
2. The manager reassigns leads, deals and tasks. *Implemented.*
3. Access ends. History stays with the records. *Implemented.*
4. A Workflow Studio process checks equipment, documents and accounts. *Planned.*

### 11.4 Scenario D: owner's question, governed answer

1. The owner asks JANE why fewer viewings took place this month. *In development for the conversation.*
2. JANE requests the viewing outcome report through an authorized capability. *The read list presently contains sales progress and performance reports. This report would be an addition.*
3. CASMIQ calculates and shows the figures. *Calculation implemented.*
4. JANE drafts possible explanations, each related to a figure, and says what the data cannot show. *Planned.*
5. The owner saves the view as a report and sends it to the managers. *Saving and sharing implemented.*

### 11.5 Scenario E: a different industry

A training provider receives course inquiries, assigns advisers, books orientation visits, obtains approval for discounts and reports enrolments. Contacts, leads, assignment, tasks, deals, requests and reports could be used as they are. "Course" and "orientation visit" would need a small solution module in place of property and viewing. *Conceptual. This has not been built.*

## 12. Open questions

| # | Question | Flow |
|---|---|---|
| Q17 | Should an unanswered handover ever change its state automatically after a long time? Today it never does | 3.2 |
| Q18 | Which existing flow should be the Workflow Studio pilot? | 7.3 |
| Q19 | May a customer receive a message prepared by an assistant or process, and who confirms it? | 6, 7 |

---

[CASMIQ documentation index](README.md) · Previous: [Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) · Next: [Implementation plan](05-IMPLEMENTATION-PLAN.md)
