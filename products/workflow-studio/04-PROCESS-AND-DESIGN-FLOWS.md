# 04. Process and design flows

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Each flow states its own status |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md), [06 Readiness](06-READINESS-AND-VALIDATION.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Executive model](#1-executive-process-model) · [2 Design lifecycle](#2-workflow-design-lifecycle) · [3 Execution](#3-workflow-execution-lifecycle) · [4 Events](#4-event-processing) · [5 Rules](#5-rules-and-decisions) · [6 Actions](#6-action-execution) · [7 Approval](#7-human-approval) · [8 AI](#8-ai-assisted-processing) · [9 Scenarios](#9-end-to-end-casmiq-scenarios) · [10 Schedules](#10-scheduled-and-delayed-processing) · [11 Failure](#11-failure-and-recovery) · [12 Versions](#12-version-transitions) · [13 States](#13-state-models)

The caption under each diagram says whether it shows the present behavior or a proposal. Each flow ends with the same thirteen-field summary.

## 1. Executive process model

```mermaid
flowchart TB
    subgraph Input
        A["Request or form"]
        B["Business event"]
        C["Date or schedule"]
        D["Published process<br/>and its rules"]
    end
    subgraph Process
        E["Check"] --> F["Decide by rule"]
        F --> G["Act in an application"]
        F --> H["Ask a person"]
        F --> I["Ask AI, then check"]
        G --> J["Record"]
        H --> J
        I --> J
        J --> F
    end
    subgraph Output
        K["Completed work"]
        L["Decision with person and time"]
        M["History and measures"]
        N["Visible exception"]
    end
    Input --> E
    J --> K
    J --> L
    J --> M
    J --> N
```

*Target model. Requests through the service, rules, approvals, history and three actions work today. Business events, schedules, forms and AI are planned.*

| Input | Process | Output |
|---|---|---|
| What happened, who asks, what data | Follow the published version step by step | A result, a decision or a clearly named problem |

## 2. Workflow design lifecycle

```mermaid
flowchart TD
    A["1 Define the business objective"] --> B["2 Create from template,<br/>copy or empty"]
    B --> C["3 Configure trigger"]
    C --> D["4 Configure conditions"]
    D --> E["5 Configure actions"]
    E --> F["6 Establish paths,<br/>including failure"]
    F --> G["7 Configure approvals<br/>and deadlines"]
    G --> H{"8 Validate"}
    H -->|"problems"| D
    H -->|"valid"| I["9 Test or simulate"]
    I -->|"not as intended"| D
    I --> J["10 Review by a second person"]
    J -->|"returned"| D
    J -->|"accepted"| K["11 Publish a version"]
    K --> L["12 Activate the trigger"]
    L --> M["Observe and improve"]
    M --> B
```

*Steps 2 to 8 and 11 exist. Step 9 is a browser simulation of paths, without real data. Steps 10 and 12 are planned.*

| Stage | Question to answer | Today |
|---|---|---|
| 1 Objective | What should be better, for whom, and how will we notice? | Outside the product; description and owner fields |
| 2 Create | Which known process is nearest? | Five templates, copy, empty |
| 3 Trigger | What starts it, and what data arrives? | Can be defined; only manual and API starts run |
| 4 Conditions | Which cases differ? What is the default? | Expressions and outcomes |
| 5 Actions | What may the software do by itself? | Registry; three executable actions |
| 6 Paths | What if a step fails? | Failure and timeout paths |
| 7 Approvals | Who decides, by when, and what if nobody does? | Approval and due time; assignment not enforced |
| 8 Validate | Is the process complete and permitted? | Implemented |
| 9 Test | Does it do what we meant? | Path simulation only |
| 10 Review | Does a second person agree? | Outside the product |
| 11 Publish | Which exact version is valid? | Implemented |
| 12 Activate | When does it begin to work by itself? | Planned with triggers |

| Field | Specification |
|---|---|
| Purpose | Turn an intention into a checked, published process |
| Trigger | A person decides to standardize or change a process |
| Actors | Process owner, designer, reviewer, publisher |
| Inputs | Objective, rules, responsible people, action catalog |
| Preconditions | Permission to create; connections known |
| Processing steps | As shown in the diagram |
| Decision points | Valid or not; matches the intention or not; approved or returned |
| Outputs | Numbered version with checksum and action lock |
| Alternative paths | Copy an existing workflow; keep a draft for later; archive |
| Error conditions | Two people edit; action not available; validation problem |
| Recovery | Reload and compare; replace the action; correct at the named step |
| Business value | Process knowledge becomes visible, testable and transferable |
| Implementation status | **Implemented** for draft, validation and publishing; simulation is a **Prototype**; review and activation **Planned** |

## 3. Workflow execution lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor U as User or application
    participant S as Platform service
    participant D as Database
    participant E as Durable engine
    participant W as Interpreter
    participant X as Action or person
    U->>S: Start workflow with input
    S->>S: Check permission, version and input
    S->>D: Record run as queued
    S->>E: Start with run identifier
    S-->>U: Run identifier
    E->>W: Deliver work
    loop For each step
        W->>D: Record step started
        W->>X: Perform or wait
        X-->>W: Result, decision or error
        W->>D: Record result and outcome
        W->>W: Evaluate paths, choose next step
    end
    W->>D: Record final state and output
```

*Current behavior for manual and API starts. If the engine is not available at message 4, the run stays queued and a relay starts it later.*

The complete lifecycle asked of the product, with its present state:

| Stage | What happens | Status |
|---|---|---|
| Event reception | A signed event is stored | Planned |
| Trigger matching | Workflows that listen to this event are found; filters are evaluated | Planned |
| Workflow selection | Explicit in a manual or API start | Implemented |
| Version selection | Current version, or a named version that is not retired | Implemented |
| Execution initialization | Run recorded, then started | Implemented |
| Context preparation | Input available under defined names | Implemented |
| Condition evaluation | Expression, outcome, default | Implemented |
| Action execution | Checked call with key and time limit | Implemented |
| State persistence | Each transition stored | Implemented |
| Completion | Completed, failed or cancelled | Implemented |
| Execution recording | History, tasks, files, errors | Implemented |

| Field | Specification |
|---|---|
| Purpose | Execute one case according to one version |
| Trigger | Authorized start; later event, form or schedule |
| Actors | Starter, engine, participants |
| Inputs | Input data, version, optional duplicate key |
| Preconditions | Published version, valid input, permission |
| Processing steps | See the sequence diagram |
| Decision points | Which path; repeat, continue or fail; wait or proceed |
| Outputs | Final state, step results, files, history |
| Alternative paths | Duplicate start returns the first run; cancellation; timeout path |
| Error conditions | Invalid input, engine unavailable, no matching path, step budget reached |
| Recovery | Automatic continuation after restart; background start; new run after a correction |
| Business value | A case keeps moving and can always be explained |
| Implementation status | **Implemented** for manual and API starts |

## 4. Event processing

```mermaid
flowchart TD
    A["Application commits a<br/>business change and its event"] --> B["Deliver signed message"]
    B --> C{"Signature and<br/>age valid?"}
    C -->|"no"| X["Refuse, record reason"]
    C -->|"yes"| D{"Identifier<br/>already known?"}
    D -->|"yes"| Y["Confirm, do nothing more"]
    D -->|"no"| E["Store in inbox,<br/>confirm receipt"]
    E --> F["Organization from<br/>registered source"]
    F --> G["Find published workflows<br/>for this event type"]
    G --> H{"Filter matches?"}
    H -->|"no"| Z["Record as not applicable"]
    H -->|"yes"| I["Start one run per workflow<br/>with event-based key"]
    I --> J["Link event and run"]
    E -->|"cannot be processed"| Q["Review list"]
```

*Proposed. CASMIQ already produces and can deliver signed events; the receiving side in Workflow Studio does not exist.*

**Protection against loops.** A workflow changes a record, the record change creates an event, the event starts the workflow again. The connector must therefore mark changes made by a workflow with the run identifier, and a trigger must by default ignore events caused by the same workflow. A limit per record and period is the second barrier.

**Order of events.** Events can arrive late or in a different order. A workflow must read the current state before it acts and must not rely on the event as the latest truth.

| Field | Specification |
|---|---|
| Purpose | Start the right process once when something relevant happens |
| Trigger | Business change in a registered application |
| Actors | Source application, event receiver, engine |
| Inputs | Event type, identifier, time, subject, organization source |
| Preconditions | Registered source, valid signature, published workflow |
| Processing steps | Generate, deliver, verify, store, match, filter, start, link |
| Decision points | Valid; known; applicable; allowed |
| Outputs | Zero or more runs, each linked to the event |
| Alternative paths | Repeat a stored event after a repair; ignore an event outside its purpose |
| Error conditions | Forged, late, unknown or incomplete event; source assigned to another organization |
| Recovery | Source repeats delivery; inbox repeats processing; review list for the rest |
| Business value | Response begins when it matters and does not depend on someone looking |
| Implementation status | **Planned** (C-10, WP-02, WP-07) |

## 5. Rules and decisions

```mermaid
flowchart TD
    A["Step completed"] --> B["Collect outgoing paths"]
    B --> C{"First expression<br/>that is true?"}
    C -->|"found"| N["Go to that step"]
    C -->|"none"| D{"Path for this<br/>outcome?"}
    D -->|"found"| N
    D -->|"none"| E{"Default path?"}
    E -->|"found"| N
    E -->|"none"| F{"Any outgoing<br/>path at all?"}
    F -->|"no"| G["Run is complete"]
    F -->|"yes"| H["Run fails:<br/>no matching path"]
    C -->|"expression error"| I["Run fails:<br/>expression error"]
```

*Current behavior of the interpreter.*

Practical rules for designers:

- **Always define a default path.** It should normally lead to a person, not to an automatic action.
- **Order matters** when several expressions could be true. The first one wins.
- **Nested conditions** are modeled as several condition steps, or as one expression with "and" and "or". Two readable steps are better than one clever expression.
- **Multiple decision paths** are several expressions from the same step, for example small, medium and large amounts.
- **Missing data** needs its own path. "Amount is unknown" is different from "amount is small".
- **Data validation** happens at the start through the input schema. Rules should not have to repair wrong input.
- Do not label paths only with "yes" and "no": at this revision such a workflow stops at run time (G-05).

| Field | Specification |
|---|---|
| Purpose | Choose the next step in a way that can be repeated and explained |
| Trigger | A step has ended |
| Actors | Engine; designer as author of the rule |
| Inputs | Outcome of the step, run data, paths |
| Preconditions | Referenced data exists |
| Processing steps | As shown |
| Decision points | Expression, outcome, default |
| Outputs | One next step, or the end |
| Alternative paths | Send unclear cases to a person |
| Error conditions | No matching path, invalid expression, missing data |
| Recovery | Correct the definition, publish, start again |
| Business value | Policy is explicit and applied the same way to every case |
| Implementation status | **Implemented** in the engine; designer support is a **Prototype** (C-12) |

## 6. Action execution

```mermaid
flowchart TD
    A["Step names an action"] --> B{"Same fingerprint<br/>as published?"}
    B -->|"no"| X1["Fail: action changed"]
    B -->|"yes"| C{"Revoked?"}
    C -->|"yes"| X2["Fail: action revoked"]
    C -->|"no"| D["Fill parameters from<br/>fixed values and expressions"]
    D --> E{"Input matches<br/>schema?"}
    E -->|"no"| X3["Fail: invalid input"]
    E -->|"yes"| F["Resolve connection<br/>and scope"]
    F --> G["Execute with key<br/>and time limit"]
    G --> H{"Result"}
    H -->|"temporary error"| R{"Attempts left?"}
    R -->|"yes"| W["Wait longer"] --> G
    R -->|"no"| P["Failure policy"]
    H -->|"permanent error"| P
    H -->|"success"| I{"Output matches<br/>schema?"}
    I -->|"no"| P
    I -->|"yes"| J["Record result, continue"]
    P --> K["Fail the run, or continue,<br/>or take the failure path"]
```

*Current behavior. The exact order of the first checks is simplified. For a connected application, the application's own permission check follows inside "Execute".*

| Field | Specification |
|---|---|
| Purpose | Turn a configured step into one authorized operation |
| Trigger | The run reaches an action step |
| Actors | Engine, connector, target application |
| Inputs | Action reference, parameters, connection, key |
| Preconditions | Action locked at publishing; connection ready |
| Processing steps | As shown |
| Decision points | Unchanged, permitted, valid, repeatable |
| Outputs | Typed result, file or typed error |
| Alternative paths | Failure path; continue despite failure; execution in the customer's network |
| Error conditions | Changed or revoked action, invalid data, refusal, timeout, provider outage |
| Recovery | Repeat with the same key; renew the connection; ask the target before repeating an uncertain action |
| Business value | Routine work is done without giving software unlimited access |
| Implementation status | **Implemented** for three actions; application actions **Planned** (WP-07) |

## 7. Human approval

```mermaid
sequenceDiagram
    autonumber
    participant W as Engine
    participant S as Platform service
    participant A as Approver
    participant M as Substitute or manager
    W->>S: Open approval with due time
    Note over W: Run waits without using a process
    S-->>A: Notify and show request
    alt Decision in time
        A->>S: Approve or reject, with reason
        S->>S: Check right to decide, claim once
        S->>W: Continue with decision
        W->>W: Follow approved or rejected path
    else Warning time reached
        S-->>A: Remind
        S-->>M: Escalate
        M->>S: Decide in own name
        S->>W: Continue with decision
    else Due time passed
        W->>S: Mark as expired
        W->>W: Follow timeout path
    end
```

*Combined view. Opening, waiting, one-time decision, continuation and timeout are current. Notification, the check of the assigned person, reminder, escalation and substitute are planned.*

A good approval request contains: the exact action that will follow, the record concerned, the reason, relevant facts, the requester, the due time and the effect of both answers. If the facts change while the request waits, the approver must see that before deciding.

| Field | Specification |
|---|---|
| Purpose | Obtain an accountable decision and continue accordingly |
| Trigger | The run reaches an approval step |
| Actors | Requester, approver, substitute, manager |
| Inputs | Request, facts, due time |
| Preconditions | Approver can be determined; request is complete |
| Processing steps | Create, assign, wait, review, decide, resume, execute |
| Decision points | Approved, rejected, expired; right to decide |
| Outputs | Recorded decision; continued run |
| Alternative paths | Return for correction as a new run; several stages in sequence; escalation |
| Error conditions | Nobody responsible; double decision; run cancelled meanwhile |
| Recovery | Named fallback owner; second decision refused; reopen if the engine did not accept it |
| Business value | Fast decisions without loss of control |
| Implementation status | **Implemented** in the service for one approver step; assignment and escalation **Planned** (C-27, WP-03); screens **Prototype** |

## 8. AI-assisted processing

```mermaid
sequenceDiagram
    autonumber
    participant W as Engine
    participant A as AI adapter
    participant M as MJETHRO-AI
    participant R as Rules
    participant P as Person
    participant C as Application
    W->>A: Step with permitted fields and result schema
    A->>A: Check data class and budget
    A->>M: Task, minimum context, schema, limit
    M-->>A: Structured answer with evidence
    A->>A: Check structure, evidence and identifiers
    alt Answer usable
        A->>R: Checked data
        alt Clear and low risk
            R->>C: Authorized action
        else Uncertain or consequential
            R->>P: Proposal with source
            P->>C: Approved or corrected action
        end
    else Not usable, limit or outage
        A->>P: Manual task, no AI result
    end
    A->>W: Outcome, usage and reviewer
```

*Proposed. No connection to MJETHRO-AI exists.*

| Field | Specification |
|---|---|
| Purpose | Use AI to interpret or draft without giving it authority |
| Trigger | The run reaches an AI step |
| Actors | Engine, MJETHRO-AI, reviewer |
| Inputs | Permitted fields, task, result schema, limits |
| Preconditions | AI enabled for the organization; fallback path defined |
| Processing steps | As shown |
| Decision points | Usable or not; low risk or not; approved, corrected or refused |
| Outputs | Checked data; proposal; usage record |
| Alternative paths | Manual processing; fixed rule; stored earlier answer after a restart |
| Error conditions | Invalid structure, no evidence, refusal, timeout, budget, hostile text |
| Recovery | One controlled repetition, then the fallback |
| Business value | Untidy information becomes usable, with responsibility unchanged |
| Implementation status | **Planned** (C-29, WP-08) |

## 9. End-to-end CASMIQ scenarios

These scenarios are **illustrative**. They show how the products could work together. No scenario runs end to end today, and all names of steps are examples.

### 9.1 Scenario A: Automated customer follow-up

A customer inquiry enters CASMIQ. The process makes sure that someone is responsible and that a follow-up really happens.

```mermaid
flowchart TD
    A["Inquiry becomes a lead<br/>in CASMIQ"] -.->|"event"| B["Workflow starts"]
    B --> C["Read lead summary<br/>with permission"]
    C --> D{"Responsible<br/>person?"}
    D -->|"no"| E["Task for team lead:<br/>assign"]
    E --> F
    D -->|"yes"| F["Create follow-up task<br/>in CASMIQ"]
    F --> G["Wait for agreed period"]
    G --> H{"Activity recorded<br/>since then?"}
    H -->|"yes"| Z["End: followed up"]
    H -->|"no, first time"| I["Remind the agent"]
    I --> G2["Wait shorter period"]
    G2 --> J{"Activity<br/>recorded?"}
    J -->|"yes"| Z
    J -->|"no"| K["Escalate to manager<br/>with history"]
    K --> L{"Manager decides"}
    L -->|"reassign"| M["Change responsible person<br/>in CASMIQ"]
    L -->|"close with reason"| N["End: closed"]
    M --> Z2["End: new follow-up<br/>starts as a new run"]
```

*Illustrative and proposed.*

| Stage | Product | Status |
|---|---|---|
| Lead capture, responsible person, activities | CASMIQ | Working in staging |
| Event recorded and deliverable | CASMIQ | Working; delivery off by default |
| Built-in reminders and automation rules | CASMIQ | Working; rules off by default |
| Event starts workflow | Workflow Studio | Planned |
| Wait, decide, human task, history | Workflow Studio | Implemented in the platform |
| Read lead, create task, change responsible person | Connector | Planned |
| Escalation to a named manager | Workflow Studio | Planned |

**Design notes.** The process checks the *result* (was there an activity?) and not only the reminder. It ends by itself when the lead is closed. It sends nothing to the customer. Because CASMIQ already reminds, the two reminders must not run together (Q-02).

### 9.2 Scenario B: AI-assisted inquiry processing

A customer writes: "Good evening, looking for a two-bedroom near the business district, budget around five million, can visit Saturday."

```mermaid
flowchart TD
    A["Message in CASMIQ"] -.-> B["Workflow starts"]
    B --> C["AI step: category, needs,<br/>budget, date, evidence"]
    C --> D{"Valid structure and<br/>evidence in text?"}
    D -->|"no"| M["Person reads and<br/>completes the data"]
    D -->|"yes"| E{"Rules"}
    E -->|"complaint or legal matter"| P["Supervisor task"]
    E -->|"new inquiry, complete"| Q["Proposal: requirement<br/>and next step"]
    E -->|"important data missing"| R["Draft question<br/>to the customer"]
    M --> E
    Q --> H{"Agent confirms<br/>or corrects"}
    R --> H
    H -->|"confirmed"| S["Record requirement and<br/>create task in CASMIQ"]
    H -->|"refused"| T["Record reason"]
```

*Illustrative and proposed.*

An example of the structured answer, with invented data:

```json
{
  "category": "new_inquiry",
  "needs": { "type": "condominium", "bedrooms": 2, "area": "business district" },
  "budget": { "amount": 5000000, "currency": "unknown", "certainty": "approximate" },
  "requestedVisit": { "day": "saturday", "date": "unknown" },
  "evidence": { "budget": "budget around five million", "requestedVisit": "can visit Saturday" },
  "missing": ["currency", "exact date"]
}
```

The answer contains a mistake on purpose: the customer did not say "condominium". The evidence check finds that this value has no source in the text and marks it for the agent. "Unknown" is a correct answer; a guess is not. MJETHRO-AI interprets, Workflow Studio checks and routes, the agent confirms, CASMIQ stores.

| Stage | Status |
|---|---|
| Message in CASMIQ | Depends on the connected channel |
| Structured interpretation | Capability of the MJETHRO-AI preview with synthetic data; this contract does not exist |
| Validation, rules, person | Rules and tasks implemented; AI validation planned |
| Writing to CASMIQ | Planned |

### 9.3 Scenario C: Operational request approval

```mermaid
stateDiagram-v2
    [*] --> Checking: request submitted
    Checking --> Returned: data missing
    Checking --> Accepted: below limit
    Checking --> FirstApproval: approval needed
    FirstApproval --> Declined: rejected
    FirstApproval --> Accepted: approved, one stage enough
    FirstApproval --> SecondApproval: approved, higher amount
    FirstApproval --> Escalated: no answer in time
    Escalated --> SecondApproval: manager takes over
    SecondApproval --> Accepted: approved
    SecondApproval --> Declined: rejected
    Accepted --> Carried: action completed
    Accepted --> Repair: action failed
    Repair --> Carried: corrected
    Carried --> [*]
    Declined --> [*]
    Returned --> [*]
```

*Illustrative and proposed as a whole. The simple form with one limit, one approver and approve or reject was executed on the platform on 2026-12-25: see [demonstration DEMO-1](06-READINESS-AND-VALIDATION.md#demo-1-conditional-approval).*

| Stage | Status |
|---|---|
| Amount rule, wait, approve, reject, time out | Implemented |
| Choosing the approver, blocking self-approval, substitute, escalation | Planned |
| Request screen | Prototype |
| CASMIQ's own request approvals | Working in CASMIQ, separate from Workflow Studio |

**When to use which.** If the request concerns a CASMIQ record and one approval chain is enough, CASMIQ's own function is simpler. Workflow Studio is useful when several departments, systems or waiting periods are involved.

### 9.4 Scenario D: Cross-technology operational intelligence

```mermaid
sequenceDiagram
    autonumber
    actor M as Manager
    participant W as Workflow Studio
    participant R as Report Studio
    participant J as JANE
    participant A as MJETHRO-AI
    W->>W: Execute process, keep records
    R->>W: Request described data for this viewer
    W-->>R: Runs, durations, outcomes within permission
    R-->>M: Report: approval step takes longest
    M->>J: Why are approvals slow this week?
    J->>A: Plan question with user identity
    A->>W: Read permitted measures and open tasks
    W-->>A: Facts with period and definition
    A-->>J: Explanation with sources
    J-->>M: Facts, possible reasons, link to tasks
    Note over J,M: JANE explains. The manager decides and acts.
```

*Illustrative and conceptual. None of these connections exists.*

| Product | Contributes | Must not |
|---|---|---|
| Workflow Studio | Authoritative execution records and measures | Create presentation or interpretation |
| Report Studio | Report from described data | Recalculate under the same name |
| MJETHRO-AI | Understanding of the question, grounded explanation | Invent causes; change a process |
| JANE | Conversation in CASMIQ | Approve or repair |

A possible reason ("two approvers are absent") must be marked as an interpretation unless the data shows it.

## 10. Scheduled and delayed processing

```mermaid
flowchart LR
    subgraph InRun["Inside a run: current"]
        A["Delay for a period<br/>or until a date"] --> B["Continue"]
        C["Human step with<br/>due time"] -->|"decision"| B
        C -->|"time passed"| D["Timeout path"]
    end
    subgraph Start["Start by time: planned"]
        E["Schedule with<br/>time zone"] --> F{"Active and<br/>not yet started<br/>for this time?"}
        F -->|"yes"| G["Start one run"]
        F -->|"no"| H["Do nothing"]
    end
```

*Left: current. Right: proposed.*

| Need | Model |
|---|---|
| Remind three days after contact | Delay in the run, then **check again** whether the reminder is still needed |
| Decision within two days | Due time and timeout path |
| Daily overview at 8:00 | Schedule (planned) |
| Stop a planned reminder when the customer replies | Event wait (planned); until then: check after the delay |
| Escalate during working hours only | Business calendar (planned) |
| Cancel future work | Cancel the run; its timers end with it |

| Field | Specification |
|---|---|
| Purpose | Let a process act at the right time without a person watching the clock |
| Trigger | Time reached |
| Actors | Engine, scheduler, assignee |
| Inputs | Period, date, time zone, calendar |
| Preconditions | Run waits, or schedule is active |
| Processing steps | Store timer, wait, wake, check whether still relevant, continue |
| Decision points | Still needed; working time; overlapping run |
| Outputs | Continued step or new run |
| Alternative paths | Skip, catch up once, cancel |
| Error conditions | Invalid date, missed start after outage, changed time zone |
| Recovery | Stored timers continue after restart; defined rule for missed starts |
| Business value | Reliable reminders and regular work |
| Implementation status | Delay and due time **Implemented**; schedules, calendars and event waits **Planned** (WP-02, WP-10) |

## 11. Failure and recovery

```mermaid
flowchart TD
    A["Something went wrong"] --> B{"What kind?"}
    B -->|"definition or input invalid"| C["Refuse before start"]
    B -->|"temporary, for example network"| D["Repeat with growing pause<br/>and same key"]
    D -->|"works"| OK["Continue"]
    D -->|"limit reached"| P{"Failure policy"}
    B -->|"permanent, for example refused"| P
    P -->|"failure path"| E["Defined alternative,<br/>often a person"]
    P -->|"continue"| OK
    P -->|"stop"| F["Run failed, cause recorded"]
    B -->|"unclear whether effect happened"| G["Ask the target system"]
    G -->|"done"| OK
    G -->|"not done"| D
    G -->|"unknown"| H["Person decides"]
    B -->|"worker stopped"| I["Another worker continues<br/>from stored state"] --> OK
    F -.-> J["Operator: repair and repeat step"]
    J -.-> OK
    F -.-> K["Compensating business action"]
```

*Solid lines are current, except the general rule for unclear effects, which exists only for the file upload. Dotted lines are planned or conceptual.*

| Failure | Behavior | Status |
|---|---|---|
| Validation failure | No publication or no start; named problem | Implemented |
| Action failure | Repeat, then failure policy | Implemented |
| Integration failure | As an action failure; missing consent has its own code | Implemented |
| AI failure | Fallback path without AI | Planned |
| Timeout of a person | Timeout path | Implemented |
| Duplicate start | First run is returned | Implemented |
| Duplicate event | Known identifier is ignored | Planned |
| Manual intervention | Cancel today; repair later | Partly |
| Compensation | Defined business action with permission | Conceptual |
| Termination | Failed or cancelled with cause | Implemented |
| Recovery after a crash | Continue without repetition of recorded transitions | Implemented and tested |

A typical wrong solution is to "just run it again". If the first attempt sent a message or created a record, the customer receives it twice. That is why every action declares how it behaves when repeated.

| Field | Specification |
|---|---|
| Purpose | Limit damage, keep the truth visible and continue where it is safe |
| Trigger | Error, timeout, crash or outage |
| Actors | Engine, operator, process owner |
| Inputs | Error class, attempt, effect declaration |
| Preconditions | Failure policy defined |
| Processing steps | As shown |
| Decision points | Temporary, permanent or unclear; repeat, alternative or stop |
| Outputs | Continued run, visible failure, or repair case |
| Alternative paths | Failure path to a person; new run with reference to the failed one |
| Error conditions | Second failure during repair; effect cannot be verified |
| Recovery | Automatic for temporary errors and crashes; operator for the rest |
| Business value | Problems are found by staff and not by customers |
| Implementation status | Automatic part **Implemented**; operator repair **Planned** (C-24, WP-05) |

## 12. Version transitions

```mermaid
sequenceDiagram
    autonumber
    actor D as Designer
    participant S as Service
    participant O as Running work
    D->>S: Publish version 1
    S-->>O: Run A starts on version 1
    Note over O: Run A waits for approval
    D->>S: Change draft, publish version 2
    S-->>O: Run B starts on version 2
    Note over O: Run A continues on version 1
    O-->>S: Run A completes, recorded as version 1
    D->>S: Problem found: use version 1 again
    S-->>O: Run C starts on version 1
```

*Messages 1 to 5 are current and were demonstrated. Making an earlier version current again is planned; starting a named earlier version is possible today.*

| Field | Specification |
|---|---|
| Purpose | Improve a process without disturbing open cases |
| Trigger | A designer publishes a change |
| Actors | Designer, publisher, process owner |
| Inputs | Changed draft, reason |
| Preconditions | Draft valid; change understood |
| Processing steps | Edit, validate, compare, review, publish; old runs continue |
| Decision points | Is running work affected; must the old version be retired |
| Outputs | New current version; unchanged running work |
| Alternative paths | Retire, roll back, cancel and restart, migrate with approval |
| Error conditions | Identical content; action no longer available; urgent error in the old version |
| Recovery | Start an earlier version; revoke a dangerous action |
| Business value | Improvement becomes routine and old decisions stay explainable |
| Implementation status | Publish and pinning **Implemented**; comparison, rollback and migration **Planned** (C-07, WP-04) |

## 13. State models

A workflow and a run have different lives. "Active" describes a process that starts by itself; "running" describes one case.

### 13.1 Definition states

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validated: validation without errors
    Validated --> Draft: content changed
    Validated --> Published: publish
    Draft --> Published: publish, includes validation
    Published --> Published: publish next version
    Published --> Retired: withdraw
    Draft --> Archived: archive
    Published --> Archived: archive
    Archived --> [*]
```

*Draft, validated, published and retired are states in the platform; archiving is a separate mark. The user function for retiring is planned. Editing the draft of a published workflow does not withdraw the published version.*

| Candidate state from the product direction | Decision |
|---|---|
| Draft, validated, published, retired | Kept |
| Active and inactive | Should belong to the **trigger**, not to the definition: a published workflow can be started by hand while its schedule is paused. Planned with WP-02 |
| Archived | Kept as a mark that hides the workflow and prevents changes and starts |

### 13.2 Execution states

```mermaid
stateDiagram-v2
    [*] --> Queued: accepted
    Queued --> Running: engine started
    Queued --> Cancelled: cancelled before start
    Running --> Waiting: human step
    Waiting --> Running: decision or due time
    Running --> Completed: end reached
    Running --> Failed: error without path
    Running --> Cancelled: cancelled
    Waiting --> Cancelled: cancelled
    Completed --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

*Current states.*

| Candidate state | In the platform |
|---|---|
| Pending | Queued |
| Running | Running. A run in a delay step also appears as running |
| Waiting, awaiting approval | One state, Waiting; the open task shows whether it is a task or an approval |
| Completed, failed, cancelled | Same. A rejected approval normally leads to *completed*, because the process worked as designed |

A future repair function (WP-05) needs a transition from Failed back to Running, or a linked new run. The second option keeps "failed" final and is recommended for the first version.

### 13.3 Task states

Open, then **completed** (with an outcome), **expired** (due time passed) or **cancelled** (the run was cancelled). *Current.* A reassignment or escalation will add events to an open task and not new final states (WP-03).
