# 02. Product design and specifications

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Stated for each capability in [section 2](#2-capability-catalog) |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [01 Purpose](01-PURPOSE-AND-VISION.md), [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md), [04 Flows](04-PROCESS-AND-DESIGN-FLOWS.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Design principles](#1-design-principles) · [2 Catalog](#2-capability-catalog) · [3 Specifications](#3-capability-specifications) · [4 Definition](#4-workflow-definition) · [5 Quality](#5-non-functional-requirements) · [6 Interaction design](#6-interaction-design) · [7 Domain model](#7-domain-and-execution-model) · [8 Use cases](#8-practical-use-cases)

This document says what Workflow Studio does and must do. It replaces the earlier `DESIGN.md`. How it is built is in [03](03-ARCHITECTURE-AND-TECHNOLOGY.md); how it behaves over time is in [04](04-PROCESS-AND-DESIGN-FLOWS.md).

> **How to read the status.** The Workflow Studio platform described here is a separate product under development with its own service and engine. It is not in production and it is not connected to CASMIQ. "Implemented" means tested code on `main` within the stated scope. The labels are defined in [06, section 2](06-READINESS-AND-VALIDATION.md#2-readiness-matrix).

## 1. Design principles

1. **One definition, several views.** A list for people who think in steps, a canvas for people who think in flows, an assistant for people who start from a sentence. All edit the same definition.
2. **What was reviewed is what runs.** Publishing freezes the process and the exact actions it uses.
3. **Rules decide, people approve, AI assists.** The three roles are different step types with different evidence.
4. **The application stays in charge of its records.** A workflow asks an application to act. The application may refuse.
5. **Show the state honestly.** Saved, valid, published, connected, simulated and running are different facts and must look different.
6. **Failure is part of the design.** Every step needs an answer to "what if this does not work or nobody responds?".
7. **Waiting is normal.** A process that takes three weeks is not an error. It must not depend on an open browser or a running machine.
8. **Reusable core, specific edges.** Real estate terms belong in connectors, templates and packages, never in the engine.

## 2. Capability catalog

Identifiers C-01 to C-36 are stable and belong to Workflow Studio only. (MJETHRO-AI uses its own CAP identifiers.) Innovations I-01 to I-11 are defined in [01, section 3](01-PURPOSE-AND-VISION.md#3-innovation-strategy).

| ID | Capability | Area | Status |
|---|---|---|---|
| C-01 | [Visual canvas editing](#c-01-visual-canvas-editing) | Visual Workflow Designer (I-01) | Prototype |
| C-02 | [Step list, inspector and multiple views](#c-02-step-list-inspector-and-multiple-views) | Visual Workflow Designer (I-01) | Prototype |
| C-03 | [Workflow templates](#c-03-workflow-templates) | Visual Workflow Designer (I-01) | Prototype |
| C-04 | [Definition format and draft storage](#c-04-definition-format-and-draft-storage) | Workflow definitions (I-02, I-09) | Implemented |
| C-05 | [Workflow validation](#c-05-workflow-validation) | Workflow definitions (I-02, I-09) | Implemented |
| C-06 | [Publishing and immutable versions](#c-06-publishing-and-immutable-versions) | Workflow definitions (I-02, I-09) | Implemented |
| C-07 | [Version comparison, governance and portability](#c-07-version-comparison-governance-and-portability) | Workflow definitions (I-02, I-09) | Planned (WP-04) |
| C-08 | [Manual and API start](#c-08-manual-and-api-start) | Workflow triggers (I-04) | Implemented (service) |
| C-09 | [Form submission trigger](#c-09-form-submission-trigger) | Workflow triggers (I-04) | Prototype in the browser; server intake planned (WP-02) |
| C-10 | [Business event trigger](#c-10-business-event-trigger) | Workflow triggers (I-04) | Planned (WP-02) |
| C-11 | [Scheduled trigger](#c-11-scheduled-trigger) | Workflow triggers (I-04) | Planned (WP-02) |
| C-12 | [Conditional branching](#c-12-conditional-branching) | Rules and conditions (I-05) | Prototype |
| C-13 | [Expressions and data mapping](#c-13-expressions-and-data-mapping) | Rules and conditions (I-05) | Implemented (engine) |
| C-14 | [Parallel paths, repetition and sub-processes](#c-14-parallel-paths-repetition-and-sub-processes) | Rules and conditions (I-05) | Planned (WP-10) |
| C-15 | [Action registry and connector manifests](#c-15-action-registry-and-connector-manifests) | Workflow actions (I-06) | Implemented |
| C-16 | [Action execution](#c-16-action-execution) | Workflow actions (I-06) | Implemented for the listed actions |
| C-17 | [Connections and credentials](#c-17-connections-and-credentials) | Workflow actions (I-06) | Implemented (framework); live provider operation Requires verification |
| C-18 | [Customer-hosted action execution](#c-18-customer-hosted-action-execution) | Workflow actions (I-06) | Implemented |
| C-19 | [Creation of custom actions](#c-19-creation-of-custom-actions) | Workflow actions (I-06) | Prototype (description only); execution planned (WP-11) |
| C-20 | [Durable workflow execution](#c-20-durable-workflow-execution) | Workflow execution (I-03, I-10) | Implemented |
| C-21 | [Delays, checkpoints and deadlines](#c-21-delays-checkpoints-and-deadlines) | Workflow execution (I-03, I-10) | Implemented (delay, checkpoint, due time); warnings and calendars planned |
| C-22 | [Retry, timeout and failure paths](#c-22-retry-timeout-and-failure-paths) | Workflow execution (I-03, I-10) | Implemented |
| C-23 | [Cancellation and automatic recovery](#c-23-cancellation-and-automatic-recovery) | Workflow execution (I-03, I-10) | Implemented |
| C-24 | [Operator repair](#c-24-operator-repair) | Workflow execution (I-03, I-10) | Planned (WP-05) |
| C-25 | [Human tasks](#c-25-human-tasks) | Human-in-the-loop processing (I-07) | Implemented (service); inbox screen is a Prototype |
| C-26 | [Approvals](#c-26-approvals) | Human-in-the-loop processing (I-07) | Implemented (service); approval screen is a Prototype |
| C-27 | [Assignment, escalation, delegation and multi-stage approval](#c-27-assignment-escalation-delegation-and-multi-stage-approval) | Human-in-the-loop processing (I-07) | Planned (WP-03) |
| C-28 | [AI-assisted workflow authoring](#c-28-ai-assisted-workflow-authoring) | AI-assisted workflow steps (I-08) | Planned (WP-08) |
| C-29 | [AI steps in running workflows](#c-29-ai-steps-in-running-workflows) | AI-assisted workflow steps (I-08) | Planned (WP-08) |
| C-30 | [Execution monitoring and history](#c-30-execution-monitoring-and-history) | Workflow management, monitoring and administration (I-10) | Implemented (service); monitor screen is a Prototype; alerts Planned (WP-06) |
| C-31 | [Audit trail](#c-31-audit-trail) | Workflow management, monitoring and administration (I-10) | Implemented |
| C-32 | [Identity, roles and organization isolation](#c-32-identity-roles-and-organization-isolation) | Workflow management, monitoring and administration (I-10) | Implemented |
| C-33 | [Outcome reporting](#c-33-outcome-reporting) | Workflow management, monitoring and administration (I-10) | Prototype (simulated data); real measures planned (WP-06, WP-09) |
| C-34 | [Business application integration](#c-34-business-application-integration) | Application integration and extensibility (I-11) | Planned (WP-07) |
| C-35 | [Workflow-to-application publishing](#c-35-workflow-to-application-publishing) | Application integration and extensibility (I-11) | Prototype (browser only) |
| C-36 | [Local execution on a workstation](#c-36-local-execution-on-a-workstation) | Application integration and extensibility (I-11) | In development (Workflow Desktop) |

Capability areas map to innovations: designer I-01; definitions I-02 and I-09; execution I-03 and I-10; triggers I-04; rules I-05; actions I-06; human work I-07; AI I-08; integration I-11.

## 3. Capability specifications

Each specification has the same sixteen fields. "Acceptance criteria" are requirements; whether they were met is recorded in [06](06-READINESS-AND-VALIDATION.md). Codes such as `workflow.read` are permission names in the platform.

### 3.1 Visual Workflow Designer (I-01)

The designer is where a business process becomes a definition. Three views (a step list, a canvas and an assistant panel) edit **one** definition, so nobody has to choose between a simple and a powerful representation.

#### C-01 Visual canvas editing

| Field | Specification |
|---|---|
| Purpose | Let a person see and shape a process as connected steps |
| Actors | Workflow designer, process owner, developer |
| Functional behavior | Shows steps as nodes and connections as labeled lines; add, move, connect, select and remove steps; zoom, automatic layout, minimap and optional stage guides |
| Inputs | Workflow draft; action library; layout positions |
| Outputs | Updated draft definition, including the saved layout |
| Preconditions | The user can read the workflow; saving needs edit permission |
| Processing requirements | Every canvas change is applied to the shared definition, not to a separate drawing. Layout is stored apart from logic so that moving a node never changes behavior |
| Business rules | Color and position carry no meaning for execution |
| Data requirements | Steps, edges and layout of the definition |
| Permission requirements | `workflow.read` to view, `workflow.update` to save |
| Constraints | No undo and redo, no import or export screen, no collaborative editing. Phones show the step list more comfortably than the canvas |
| Dependencies | C-04, C-05, C-15 |
| Error conditions | Save conflict, validation problems, connection lost while saving |
| Alternative scenarios | Edit the same process in the step list; inspect only, without edit permission |
| Acceptance criteria | A connection drawn on the canvas appears in the step list. A failed save is reported and does not silently lose work. All main actions are reachable by keyboard |
| Implementation status | **Prototype.** Editing and saving work against the platform service; recovery features listed under constraints are missing |

#### C-02 Step list, inspector and multiple views

| Field | Specification |
|---|---|
| Purpose | Give non-technical users an ordered, form-based way to configure a process |
| Actors | Business administrator, process owner |
| Functional behavior | Lists steps in order; opens an inspector for name, assignee, deadline, inputs and outgoing connections; switches between Steps, Visual and AI views or shows two together |
| Inputs | Selected step; field values |
| Outputs | Updated draft |
| Preconditions | A workflow is open |
| Processing requirements | All views read and write the same draft. Selection is kept when the view changes |
| Business rules | Raw JSON is never required for a routine change |
| Data requirements | Step properties, edges, action input schema |
| Permission requirements | As C-01 |
| Constraints | Input fields are partly generic: they are not yet generated completely from each action's schema |
| Dependencies | C-01, C-15 |
| Error conditions | Invalid duration, missing assignee, unknown action |
| Alternative scenarios | Move, reorder or delete a step from the list |
| Acceptance criteria | The same edit gives the same definition in any view. Typed text survives a refresh of the screen and is not carried to another step |
| Implementation status | **Prototype.** Works; schema-generated forms are incomplete |

#### C-03 Workflow templates

| Field | Specification |
|---|---|
| Purpose | Start from a known process instead of an empty screen |
| Actors | Process owner, business administrator |
| Functional behavior | Offers a small gallery (request review, purchase request, employee onboarding, service intake, real estate lead onboarding) and copies the chosen one into a new workflow |
| Inputs | Template choice |
| Outputs | New editable workflow draft |
| Preconditions | None beyond create permission |
| Processing requirements | A template is copied, never linked: later changes to a template do not alter existing workflows |
| Business rules | A template must not contain credentials, customer data or organization-specific identifiers |
| Data requirements | Template definition and descriptive metadata |
| Permission requirements | `workflow.create` |
| Constraints | Five built-in examples. No organization-owned templates, versions or ratings |
| Dependencies | C-04 |
| Error conditions | Template refers to an action that the organization does not have |
| Alternative scenarios | Duplicate an existing workflow instead |
| Acceptance criteria | A workflow created from a template validates, or lists exactly what must be configured first |
| Implementation status | **Prototype.** Gallery and copy work; template management is planned (WP-11) |

### 3.2 Workflow definitions (I-02, I-09)

A definition is data, not code. It can be stored, checked, compared, published, executed and explained by different components without sharing an implementation.

#### C-04 Definition format and draft storage

| Field | Specification |
|---|---|
| Purpose | Represent a process in a structured, engine-independent form and keep its drafts safely |
| Actors | Workflow designer, developer, service |
| Functional behavior | Stores a JSON document with metadata, trigger, inputs, steps, edges and layout; each save creates a new revision |
| Inputs | Definition document; expected revision |
| Outputs | Stored draft with revision number and timestamps |
| Preconditions | Document matches the published JSON Schema |
| Processing requirements | Schema check at the service boundary; optimistic concurrency: a save based on an older revision is refused |
| Business rules | Keys are stable identifiers; names may change. Archived workflows cannot be edited or started |
| Data requirements | Definition, revisions, owner, organization, area, labels |
| Permission requirements | `workflow.read`, `workflow.create`, `workflow.update`, `workflow.archive` |
| Constraints | One trigger per workflow. No loops. Expressions use one supported expression language |
| Dependencies | C-32 |
| Error conditions | Schema violation; stale revision; not found in this organization; archived |
| Alternative scenarios | Duplicate, archive, inspect revision history |
| Acceptance criteria | Two people editing at once cannot overwrite each other unnoticed. A definition from another organization is reported as not found |
| Implementation status | **Implemented** |

#### C-05 Workflow validation

| Field | Specification |
|---|---|
| Purpose | Find mistakes before a process affects real work |
| Actors | Workflow designer, service |
| Functional behavior | Checks the whole definition and returns problems with a code, a location and a message; separates errors from warnings |
| Inputs | Draft definition; action catalog; installed connectors |
| Outputs | List of problems; valid or not valid |
| Preconditions | Draft exists |
| Processing requirements | Structure and graph (cycles, unreachable steps, missing outcomes), triggers (event type, schedule expression), actions (registered, installed, supported), required inputs, assignees, waits and branches |
| Business rules | Errors block publishing. Warnings, such as a connection still to be chosen, do not block saving |
| Data requirements | Definition, action input schemas |
| Permission requirements | `workflow.read` in the current organization |
| Constraints | Does not prove business correctness, does not simulate data, and does not check who can access target records |
| Dependencies | C-04, C-15 |
| Error conditions | More than twenty defined problem codes, for example cycle, unreachable step, unregistered action, invalid schedule |
| Alternative scenarios | Validate in the editor while working; validate again at publishing |
| Acceptance criteria | Every published version passed validation at publishing time. A problem points to the step that caused it |
| Implementation status | **Implemented.** One known mismatch with execution is recorded as G-05 |

#### C-06 Publishing and immutable versions

| Field | Specification |
|---|---|
| Purpose | Make what runs exactly what was reviewed |
| Actors | Authorized designer, administrator, execution engine |
| Functional behavior | Validates the draft, resolves each action to an exact version and fingerprint, and stores a numbered version that never changes |
| Inputs | Draft revision |
| Outputs | Version number, checksum, action lock, author and time |
| Preconditions | Draft is valid; all actions resolve |
| Processing requirements | Checksum over the content; the lock records the version and digest of every action so that a later action change cannot alter a published workflow |
| Business rules | Published versions are never edited. Publishing identical content is refused. New starts use the current version unless one is named |
| Data requirements | Definition, resolved actions, source revision |
| Permission requirements | `workflow.publish` (administrator, builder) |
| Constraints | No approval step before publishing, and author and publisher may be the same person |
| Dependencies | C-05, C-15 |
| Error conditions | Validation error, unresolved action, nothing changed |
| Alternative scenarios | Start an earlier, non-retired version explicitly |
| Acceptance criteria | A change to the draft after publishing does not affect any run. The runtime refuses an action whose fingerprint differs from the lock |
| Implementation status | **Implemented** |

#### C-07 Version comparison, governance and portability

| Field | Specification |
|---|---|
| Purpose | Understand, govern, move and undo changes to a process |
| Actors | Process owner, approver, administrator |
| Functional behavior | Compare two versions; require a review before publishing; roll back to an earlier version; export and import a definition; move running work to a new version when that is safe |
| Inputs | Two versions; approval decision; package file |
| Outputs | Difference view, approval record, restored version, portable package |
| Preconditions | C-06 |
| Processing requirements | Difference by step and edge rather than raw text. Import must validate, map connections and never carry credentials |
| Business rules | Rollback creates or selects a version, it never deletes history. Running work stays on its own version unless migration is explicitly approved |
| Data requirements | Version history, mapping between steps |
| Permission requirements | Separate permissions for author, reviewer and publisher |
| Constraints | Migration of running work is a hard problem and is not promised |
| Dependencies | C-06, C-30 |
| Error conditions | Incompatible step mapping, missing action on import |
| Alternative scenarios | Keep old runs on the old version until they finish |
| Acceptance criteria | A reviewer can see what changed. A rollback restores earlier behavior for new runs only |
| Implementation status | **Planned** (WP-04). Revision history exists; the rest does not |

### 3.3 Workflow triggers (I-04)

A trigger answers "when should this process start, and with what?". The definition format describes four trigger types. **Only the manual and API start runs today.** The other three can be designed and validated, but nothing starts them yet (G-01).

#### C-08 Manual and API start

| Field | Specification |
|---|---|
| Purpose | Start a published process on request |
| Actors | Operator, application, tester |
| Functional behavior | Checks permission and input, records the run, then hands it to the engine |
| Inputs | Workflow, optional version, input data, optional duplicate key |
| Outputs | Run identifier and state |
| Preconditions | Workflow is published and not archived; version not retired |
| Processing requirements | Input is validated against the workflow's input schema. The run is recorded before the engine is called, so an accepted start is not lost if the engine is briefly unavailable |
| Business rules | The same duplicate key for the same workflow returns the existing run instead of creating a second one |
| Data requirements | Input data, start user, version |
| Permission requirements | `run.start` |
| Constraints | The Studio's run screens still use simulated runs, so real starts go through the API |
| Dependencies | C-06, C-20 |
| Error conditions | Not published, invalid input, no permission, engine unavailable (start is retried in the background) |
| Alternative scenarios | Start an earlier version for comparison |
| Acceptance criteria | Two identical starts with one duplicate key give one run. Invalid input creates no run |
| Implementation status | **Implemented** (service). The screen is a prototype |

#### C-09 Form submission trigger

| Field | Specification |
|---|---|
| Purpose | Start a process from a form that a person fills in |
| Actors | Requester, public visitor, process owner |
| Functional behavior | A published form collects structured data and starts the workflow with it |
| Inputs | Form fields |
| Outputs | New run; confirmation to the submitter |
| Preconditions | Form and workflow are published |
| Processing requirements | Validate fields, check submission limits, attach the submitter or an anonymous marker, start as C-08 |
| Business rules | A public form must have abuse protection and a clear consent text where personal data is collected |
| Data requirements | Form definition, submission |
| Permission requirements | Public or organization-only access per form |
| Constraints | The browser publisher creates a working mock form; the server-side intake does not exist |
| Dependencies | C-08, C-35 |
| Error conditions | Invalid field, form closed, too many submissions |
| Alternative scenarios | Save and continue later (conceptual) |
| Acceptance criteria | A refused submission creates no run and tells the person what to correct |
| Implementation status | **Prototype** in the browser; server intake planned (WP-02) |

#### C-10 Business event trigger

| Field | Specification |
|---|---|
| Purpose | Start a process when something happens in a business application |
| Actors | Source application, integrator |
| Functional behavior | Receives a signed event, checks it, finds matching published workflows, evaluates the filter and starts runs |
| Inputs | Event type, identifier, organization, time, subject, data |
| Outputs | Zero or more runs, linked to the event |
| Preconditions | Source is registered; the workflow listens to this event type |
| Processing requirements | Verify signature and age; store before processing; remove duplicates; filter; authorize the source for the organization; start each matching workflow once |
| Business rules | An event never carries authority by itself: the organization comes from the registered source, not from the payload. Unknown types are recorded, not guessed |
| Data requirements | Event envelope, filter expression, connection |
| Permission requirements | Source credential limited to one organization and to approved event types |
| Constraints | Design and contracts only. A loop guard is required, because actions can cause new events |
| Dependencies | C-08, C-17, C-34 |
| Error conditions | Bad signature, old message, duplicate, unknown type, filter error, organization mismatch |
| Alternative scenarios | Replay a stored event after a repair, with the original identifier |
| Acceptance criteria | Delivering one event several times starts one run per matching workflow. An event for organization A can never start work in organization B |
| Implementation status | **Planned** (WP-02). Definition, validation and envelope contract exist |

#### C-11 Scheduled trigger

| Field | Specification |
|---|---|
| Purpose | Start a process at defined times |
| Actors | Business administrator, scheduler |
| Functional behavior | Starts published workflows by a schedule in a named time zone |
| Inputs | Schedule expression, time zone, input data |
| Outputs | Run per due time |
| Preconditions | Workflow is published and the schedule is active |
| Processing requirements | One start per due time even when several workers run; defined behavior for missed times after an outage |
| Business rules | Pausing a workflow pauses its schedule. Time zone is explicit, never assumed |
| Data requirements | Schedule, last and next start |
| Permission requirements | Permission to publish and to activate a schedule |
| Constraints | Not executed today. The interpretation of daylight changes must be specified and tested |
| Dependencies | C-08, C-20 |
| Error conditions | Invalid expression, overlapping runs, missed start |
| Alternative scenarios | Catch up, skip, or run once after an outage (to be decided, Q-07) |
| Acceptance criteria | Restarting the scheduler neither loses nor doubles a due start |
| Implementation status | **Planned** (WP-02). Definition and validation exist |

### 3.4 Rules and conditions (I-05)

Rules decide which path a process takes. They are deterministic: the same data and the same version give the same decision. AI may supply data to a rule, never the authority to skip it.

#### C-12 Conditional branching

| Field | Specification |
|---|---|
| Purpose | Take different paths for different cases |
| Actors | Workflow designer, execution engine |
| Functional behavior | Evaluates the expressions on a step's outgoing connections in order, then a connection for the step's outcome, then a default |
| Inputs | Run data, connection conditions |
| Outputs | One next step |
| Preconditions | At least one path applies, or a default exists |
| Processing requirements | First matching expression wins; the chosen path is visible in history as the next recorded step |
| Business rules | A decision needs a default path or must cover every case. Missing data is not silently treated as "yes" |
| Data requirements | Expressions refer to run data only, not to live records |
| Permission requirements | None beyond the run |
| Constraints | Paths labeled only "yes" and "no" pass validation but do not match at run time; an expression and a default are needed (G-05). The evaluated condition and its values are not stored as evidence |
| Dependencies | C-05, C-13 |
| Error conditions | No matching path, expression does not parse, expression fails |
| Alternative scenarios | Route a case that matches nothing to a person |
| Acceptance criteria | For each branch a test case exists. A run with no matching path fails with a clear code instead of guessing |
| Implementation status | **Prototype.** Engine evaluation is implemented and tested; the yes and no labels offered by the designer are not aligned with it |

#### C-13 Expressions and data mapping

| Field | Specification |
|---|---|
| Purpose | Move data between steps and compute simple values without code |
| Actors | Workflow designer |
| Functional behavior | Evaluates expressions over the run's input and the outputs of earlier steps, and builds the input of an action from literals and expressions |
| Inputs | Expression text, run data |
| Outputs | Value or structured input |
| Preconditions | Referenced step has completed |
| Processing requirements | Compile once, evaluate in a restricted language without access to files, network or program code |
| Business rules | Expressions compute; they do not perform changes |
| Data requirements | Run input, step outputs |
| Permission requirements | None beyond the run |
| Constraints | No visual data picker, no test bench for expressions. Form field bindings in the format are not applied; answers are read from the step output instead |
| Dependencies | C-04 |
| Error conditions | Parse error, evaluation error, wrong type for the action |
| Alternative scenarios | Use a fixed value |
| Acceptance criteria | An expression cannot reach data of another run. An error names the expression that failed |
| Implementation status | **Implemented** (engine). Authoring support is minimal |

#### C-14 Parallel paths, repetition and sub-processes

| Field | Specification |
|---|---|
| Purpose | Express processes that do several things at once or repeat work |
| Actors | Workflow designer |
| Functional behavior | Run branches in parallel and join them; repeat steps for each item in a list; call another workflow |
| Inputs | Branch definition, item list, called workflow version |
| Outputs | Combined outputs |
| Preconditions | Definition format extended |
| Processing requirements | Join rules (all, any, quorum), limits on repetition and nesting, one history that shows all branches |
| Business rules | Limits are mandatory. A called workflow runs with the caller's organization and no wider authority |
| Data requirements | Branch and item state |
| Permission requirements | As the called actions require |
| Constraints | Not in the format today; validation refuses cycles |
| Dependencies | C-04, C-20, C-24 |
| Error conditions | Partial branch failure, limit exceeded, version of the called workflow not available |
| Alternative scenarios | Model repetition as separate runs, one per item |
| Acceptance criteria | A join never waits forever without a deadline |
| Implementation status | **Planned** (WP-10) |

### 3.5 Workflow actions (I-06)

An action is a unit of work with a contract: what it needs, what it returns, what it changes, how it can fail and where it runs. Workflows call registered actions only. There is no "run any code" step.

#### C-15 Action registry and connector manifests

| Field | Specification |
|---|---|
| Purpose | Know exactly which operations exist and what they do |
| Actors | Developer, administrator, designer, engine |
| Functional behavior | Stores versioned action descriptions delivered in connector manifests; organizations install the connectors they want |
| Inputs | Connector manifest |
| Outputs | Catalog entry: identifier, version, input and output schema, side effect, permissions, authentication, execution location, status |
| Preconditions | Manifest matches its schema |
| Processing requirements | Each version has a fingerprint. Actions can be deprecated or revoked |
| Business rules | An action must declare its side effect and its idempotency behavior. A revoked action is refused, even in published workflows |
| Data requirements | Manifests, install state per organization |
| Permission requirements | `action.read`; `connector.install` for administrators |
| Constraints | Several catalog entries, such as sending email and assigning an owner, are design-time entries without an executor; a run that reaches one fails with a clear code (G-04) |
| Dependencies | C-32 |
| Error conditions | Unknown action, connector not installed, deprecated or revoked version |
| Alternative scenarios | Register a new major version beside the old one |
| Acceptance criteria | A designer sees only actions the organization may use, and what each one changes |
| Implementation status | **Implemented** |

#### C-16 Action execution

| Field | Specification |
|---|---|
| Purpose | Perform an operation safely and return a typed result |
| Actors | Execution engine, connector |
| Functional behavior | Checks the action lock, validates input, resolves the connection, runs the action, validates output, records the result |
| Inputs | Resolved input, connection reference, idempotency key, deadline |
| Outputs | Typed output or typed error |
| Preconditions | Version locked at publishing; connection valid where required |
| Processing requirements | Input and output are checked against schemas. The key identifies one logical effect across retries. Output size is limited |
| Business rules | Errors are classified as temporary or permanent. Permanent errors are not retried |
| Data requirements | Action contract, connection, run data |
| Permission requirements | Connection scope limits the external operation |
| Constraints | Three real actions run today: render a table report as CSV, upload a file to Google Drive, and query sample customer records through a customer-hosted agent. Calls to arbitrary remote endpoints are disabled |
| Dependencies | C-15, C-17, C-20 |
| Error conditions | Invalid input or output, fingerprint mismatch, revoked, not executable, timeout, provider error |
| Alternative scenarios | Continue on failure or take a failure path (C-22) |
| Acceptance criteria | Repeating an attempt after a crash does not duplicate the effect for actions that declare idempotency |
| Implementation status | **Implemented** for the listed actions |

#### C-17 Connections and credentials

| Field | Specification |
|---|---|
| Purpose | Let workflows use external accounts without exposing secrets |
| Actors | Administrator, engine |
| Functional behavior | Creates a named connection, runs the provider's consent flow, stores the grant encrypted and refreshes access when needed |
| Inputs | Connector, provider consent |
| Outputs | Connection state: ready, needs authorization, revoked |
| Preconditions | Connector installed; administrator present |
| Processing requirements | Secrets are never part of a definition, run history or browser data. A workflow refers to a connection by name |
| Business rules | Narrow scopes first. Revoking stops future use immediately |
| Data requirements | Encrypted grant, scopes, state |
| Permission requirements | `connection.read`, `connection.manage` (administrators) |
| Constraints | One external provider flow exists. It is tested against a stand-in; operation with the live provider requires verification |
| Dependencies | C-15, C-32 |
| Error conditions | Consent denied, grant expired or revoked, wrong connector |
| Alternative scenarios | Reconnect with the same name so that published workflows continue |
| Acceptance criteria | A revoked grant stops the step with a "reauthorization required" result, not with repeated attempts |
| Implementation status | **Implemented** (framework); live provider operation **Requires verification** |

#### C-18 Customer-hosted action execution

| Field | Specification |
|---|---|
| Purpose | Use data that must stay in the customer's own environment |
| Actors | Customer administrator, agent software |
| Functional behavior | A small agent inside the customer network asks for work over an outbound connection, applies its own local policy and returns permitted fields only |
| Inputs | Signed enrollment, job description |
| Outputs | Job result |
| Preconditions | Agent enrolled and not revoked |
| Processing requirements | Short-lived credentials, time-limited job leases, local allow list for sources and fields |
| Business rules | The local policy wins over the workflow. The platform never receives the database credential |
| Data requirements | Job input and permitted output |
| Permission requirements | `agent.manage` to enroll; the agent acts only for its pool |
| Constraints | Sample records only. Update handling and offline alerting are not complete |
| Dependencies | C-16 |
| Error conditions | Agent offline, lease expired, field refused, agent revoked |
| Alternative scenarios | Run a cloud action instead |
| Acceptance criteria | No inbound network port is needed. Revocation stops new jobs |
| Implementation status | **Implemented** |

#### C-19 Creation of custom actions

| Field | Specification |
|---|---|
| Purpose | Add an operation without changing the platform |
| Actors | Developer, advanced administrator |
| Functional behavior | Guides the author through schema, permissions, test and publication of a new action |
| Inputs | Action description, implementation reference |
| Outputs | Draft action, later a reviewed version |
| Preconditions | Execution location chosen and approved |
| Processing requirements | Static checks, isolated tests, review, signature, publication |
| Business rules | Custom code never runs inside the platform process or the browser |
| Data requirements | Manifest, test cases |
| Permission requirements | Separate author, reviewer and publisher |
| Constraints | The browser creator records a description only; validation blocks publishing a workflow that uses an unregistered custom action |
| Dependencies | C-15, C-18 |
| Error conditions | Schema problem, permission too broad, review refused |
| Alternative scenarios | Ask a developer to build a connector |
| Acceptance criteria | An unreviewed action cannot execute |
| Implementation status | **Prototype** (description only); execution planned (WP-11) |

### 3.6 Workflow execution (I-03, I-10)

The engine keeps long-running work alive. A process that waits three days for an approval must survive restarts, deployments and temporary failures of other systems.

#### C-20 Durable workflow execution

| Field | Specification |
|---|---|
| Purpose | Carry a process from start to finish without losing its place |
| Actors | Execution engine, operator |
| Functional behavior | Loads the published version, executes step by step, records every transition, waits without holding resources and continues after interruption |
| Inputs | Run identifier, published version, input |
| Outputs | Final state, step outputs, history |
| Preconditions | C-06 and C-08 |
| Processing requirements | One interpreter executes every definition. Progress is stored durably, so a replacement worker continues from the recorded state |
| Business rules | A run belongs to one version and one organization for its whole life. A run has a step budget to stop runaway behavior |
| Data requirements | Run, step transitions, engine state |
| Permission requirements | Engine acts under the platform service identity and the run's organization |
| Constraints | Steps run one after another. Step output has a size limit; larger results are stored as files |
| Dependencies | C-06, C-16 |
| Error conditions | Unknown step, step budget exceeded, definition error, engine unavailable |
| Alternative scenarios | Start is queued and retried when the engine is down |
| Acceptance criteria | Forced termination of the worker during a wait or a delay does not lose or repeat a recorded transition |
| Implementation status | **Implemented** |

#### C-21 Delays, checkpoints and deadlines

| Field | Specification |
|---|---|
| Purpose | Let time be part of a process |
| Actors | Workflow designer, engine |
| Functional behavior | Waits for a duration or until a date; marks milestones; gives human steps a due time and a timeout path |
| Inputs | Duration, date expression, due period |
| Outputs | Continuation or timeout outcome |
| Preconditions | None |
| Processing requirements | Timers are stored by the engine, not held in memory |
| Business rules | A timeout is a normal outcome with its own path, not a crash |
| Data requirements | Due times per task |
| Permission requirements | None beyond the run |
| Constraints | No business calendar: working hours, weekends and holidays are not considered. Warning times are stored in the definition but not acted on |
| Dependencies | C-20, C-25 |
| Error conditions | Invalid duration or date, no timeout path defined |
| Alternative scenarios | Use a schedule to start a later process instead |
| Acceptance criteria | A deadline that passes while the worker is restarting is still applied once |
| Implementation status | **Implemented** (delay, checkpoint, due time); warnings and calendars planned |

#### C-22 Retry, timeout and failure paths

| Field | Specification |
|---|---|
| Purpose | Absorb temporary problems and make permanent ones visible |
| Actors | Engine, workflow designer |
| Functional behavior | Repeats a failed action with increasing pauses, limits its duration, then fails the run, continues, or follows a failure path |
| Inputs | Retry count, pause, timeout, failure policy |
| Outputs | Success, failure outcome, or failed run |
| Preconditions | Action declares whether it can be repeated safely |
| Processing requirements | Only temporary errors are repeated. Attempts use the same idempotency key |
| Business rules | Default: three attempts and a time limit of two minutes per attempt; the designer may set other values within limits |
| Data requirements | Step policy |
| Permission requirements | None beyond the run |
| Constraints | Repeating an operation that is not idempotent can duplicate its effect; such actions need reconciliation (WP-05) |
| Dependencies | C-16 |
| Error conditions | Attempts exhausted, permanent error, timeout |
| Alternative scenarios | Send the case to a person on failure |
| Acceptance criteria | A temporary provider failure is hidden from the user but visible in the record. A permanent failure stops quickly |
| Implementation status | **Implemented** |

#### C-23 Cancellation and automatic recovery

| Field | Specification |
|---|---|
| Purpose | Stop work on purpose, and resume after an interruption without help |
| Actors | Operator, engine |
| Functional behavior | Cancels a run at its next safe point; restarts workers without losing runs; starts accepted runs that never reached the engine |
| Inputs | Run identifier |
| Outputs | Cancelled run, or continued run |
| Preconditions | Run is not finished |
| Processing requirements | A cancellation is recorded as such and not as a failure |
| Business rules | Cancelling does not undo completed effects. The screen must say so |
| Data requirements | Run state |
| Permission requirements | `run.cancel` |
| Constraints | An action already running at an external provider may still complete |
| Dependencies | C-20 |
| Error conditions | Run already finished, engine unavailable |
| Alternative scenarios | Let the run finish and correct the result by hand |
| Acceptance criteria | Cancelled runs execute no further step. Accepted runs are either started or visibly waiting to start |
| Implementation status | **Implemented** |

#### C-24 Operator repair

| Field | Specification |
|---|---|
| Purpose | Fix a failed or stuck run without starting again from zero |
| Actors | Operator, administrator |
| Functional behavior | Retry a failed step, resume after correction, move unprocessable work to a review list, run compensating steps |
| Inputs | Failed run, chosen repair, reason |
| Outputs | Continued run or closed case |
| Preconditions | Run failed; operator is authorized for the record concerned |
| Processing requirements | Every repair is a new recorded attempt with actor and reason |
| Business rules | A repair may not change the history or the version. Compensation is a business action with its own permission, not a technical undo |
| Data requirements | Failure context, corrected input |
| Permission requirements | Separate repair permission |
| Constraints | Not available today: a failed run stays failed and a new run must be started |
| Dependencies | C-22, C-29 |
| Error conditions | Cause still present, effect already happened, input no longer valid |
| Alternative scenarios | Start a new run and reference the failed one |
| Acceptance criteria | Repairing never repeats an effect that already succeeded |
| Implementation status | **Planned** (WP-05). Compensation is **Conceptual** |

### 3.7 Human-in-the-loop processing (I-07)

People are participants in the process, not an exception to it. The engine waits for them, records what they decided and applies a deadline.

#### C-25 Human tasks

| Field | Specification |
|---|---|
| Purpose | Give a person a defined piece of work inside a process |
| Actors | Assignee, operator |
| Functional behavior | Creates a task when the run reaches the step, waits, records the answer and continues |
| Inputs | Step name, instructions, form fields, due time, context |
| Outputs | Outcome and form answers |
| Preconditions | Run reached the step |
| Processing requirements | Exactly one completion wins when two people act at once |
| Business rules | A task is evidence that work was requested. Completion records who and when |
| Data requirements | Task, answers, due time |
| Permission requirements | `task.complete`, `run.read` |
| Constraints | Form answers are stored but not checked against the form definition. The Studio inbox shows simulated tasks (G-03) |
| Dependencies | C-20, C-32 |
| Error conditions | Task already completed, run finished, outcome not allowed |
| Alternative scenarios | Task passes its due time and follows the timeout path |
| Acceptance criteria | A second completion is refused with a clear message. The run continues once |
| Implementation status | **Implemented** (service); inbox screen is a **Prototype** |

#### C-26 Approvals

| Field | Specification |
|---|---|
| Purpose | Obtain an accountable yes or no before a consequential step |
| Actors | Approver, requester |
| Functional behavior | Presents the request, waits for approve or reject, records the decision and follows the matching path |
| Inputs | Request summary, evidence, due time |
| Outputs | Approved, rejected or timed out |
| Preconditions | Run reached the approval step |
| Processing requirements | As C-25, with two permitted outcomes |
| Business rules | Rejection is a business result, not an error. Neither AI nor the workflow author can decide in place of the approver |
| Data requirements | Decision, actor, time, comment |
| Permission requirements | `task.complete`; approver-specific checks planned in C-27 |
| Constraints | One approver per step; the reason is optional data. The request does not yet show the exact proposed change in a standard form |
| Dependencies | C-25 |
| Error conditions | As C-25 |
| Alternative scenarios | Several approval steps in sequence |
| Acceptance criteria | No step after the approval runs before a decision. Each path is tested: approved, rejected, timed out |
| Implementation status | **Implemented** (service); approval screen is a **Prototype** |

#### C-27 Assignment, escalation, delegation and multi-stage approval

| Field | Specification |
|---|---|
| Purpose | Bring work to the right person, and keep it moving when that person is unavailable |
| Actors | Process owner, assignee, manager |
| Functional behavior | Resolves a user, role, group or rule to people; restricts completion to them; reassigns, reminds, escalates; supports amount-based levels and several approvers |
| Inputs | Assignment rule, organization structure, warning and escalation times |
| Outputs | Assigned task, reminders, new assignee |
| Preconditions | Directory of people and roles for the organization |
| Processing requirements | Resolve at the moment the step opens; re-check at decision time |
| Business rules | A requester does not approve their own request. A substitute acts in their own name for a named person. Escalation adds responsibility, it does not remove the record of the first assignee |
| Data requirements | Role membership, absence, approval limits |
| Permission requirements | Decision permission bound to the assignment |
| Constraints | The definition can already describe assignees, warning time and escalation, but the runtime does not yet restrict or escalate by them (G-02) |
| Dependencies | C-25, C-26, C-32 |
| Error conditions | Nobody matches the rule, assignee left the organization, no substitute |
| Alternative scenarios | Fall back to a named process owner |
| Acceptance criteria | Only an assigned or delegated person can decide. Escalation happens once per level and is visible |
| Implementation status | **Planned** (WP-03) |

### 3.8 AI-assisted workflow steps (I-08)

AI interprets and drafts. The workflow decides what happens next by rule, and a person approves what matters. MJETHRO-AI is the proposed provider of the intelligence; Workflow Studio does not build its own.

#### C-28 AI-assisted workflow authoring

| Field | Specification |
|---|---|
| Purpose | Turn a description of a process into a draft that a person can review |
| Actors | Process owner, MJETHRO-AI |
| Functional behavior | Produces a proposed definition, lists assumptions and steps it could not map, explains an existing workflow, suggests changes |
| Inputs | Plain-language description, action catalog, existing draft |
| Outputs | Draft definition or a list of proposed changes |
| Preconditions | User may edit workflows |
| Processing requirements | Output must match the definition schema and pass C-05 before it can be shown as usable |
| Business rules | A proposal is never published automatically. Unmapped steps are reported, not invented |
| Data requirements | Description, catalog the user is allowed to see |
| Permission requirements | User's own `workflow.create` or `workflow.update` |
| Constraints | The Studio's present "AI" view works with fixed keyword rules in the browser and contains no AI model. It must not be shown as AI |
| Dependencies | C-04, C-05, MJETHRO-AI |
| Error conditions | Invalid draft, unknown action, provider unavailable, cost limit reached |
| Alternative scenarios | Build by hand from a template |
| Acceptance criteria | A person sees every proposed step before saving. An invalid proposal cannot be applied |
| Implementation status | **Planned** (WP-08). A keyword demonstrator exists |

#### C-29 AI steps in running workflows

| Field | Specification |
|---|---|
| Purpose | Use AI for understanding, extraction, classification or drafting inside a controlled process |
| Actors | Engine, MJETHRO-AI, reviewer |
| Functional behavior | Prepares minimum context, calls the AI service with a required result format, validates the answer, applies rules, sends uncertain results to a person |
| Inputs | Selected run data, task instruction, result schema, limits |
| Outputs | Structured result with evidence, model and usage reference; or "no usable result" |
| Preconditions | Organization enabled AI; data class permitted; budget available |
| Processing requirements | Schema validation, evidence check, confidence or rule threshold, deadline, one recorded attempt per call |
| Business rules | AI output is data, never a decision with side effects. A change needs the same rules, permission and approval as without AI |
| Data requirements | Purpose, permitted fields, retention rule |
| Permission requirements | Workflow's data permission; no additional authority for the model |
| Constraints | Models can be wrong and confident. Model confidence alone is not a reliable gate |
| Dependencies | C-12, C-16, C-26, MJETHRO-AI |
| Error conditions | Invalid structure, refusal, timeout, low confidence, budget reached, unsafe content |
| Alternative scenarios | Fixed rule or manual task when AI is unavailable |
| Acceptance criteria | With AI switched off the workflow still completes by its fallback path. No AI answer triggers an unapproved external effect |
| Implementation status | **Planned** (WP-08). The design decision to limit AI agents to a single step type is accepted; no executor exists |

### 3.9 Workflow management, monitoring and administration (I-10)

Automation that nobody can inspect is a risk. Every run must answer: what started it, which version ran, what happened, who decided and why it stopped.

#### C-30 Execution monitoring and history

| Field | Specification |
|---|---|
| Purpose | See the state and the story of every run |
| Actors | Operator, process owner, auditor |
| Functional behavior | Lists runs with filters; shows version, input, ordered steps, outcomes, errors, tasks and files |
| Inputs | Filters, run identifier |
| Outputs | Run list and run detail |
| Preconditions | `run.read` in the organization |
| Processing requirements | History comes from the recorded transitions, not from log text |
| Business rules | History is not edited. Technical errors have a stable code and a readable message |
| Data requirements | Run, step transitions, tasks, artifacts |
| Permission requirements | `run.read` |
| Constraints | The Studio's monitor displays simulated runs (G-03). There are no metrics, alerts or live updates yet |
| Dependencies | C-20 |
| Error conditions | Run not found in this organization |
| Alternative scenarios | Follow a run through the API |
| Acceptance criteria | A person who did not build the workflow can say why a run failed |
| Implementation status | **Implemented** (service); monitor screen is a **Prototype**; alerts **Planned** (WP-06) |

#### C-31 Audit trail

| Field | Specification |
|---|---|
| Purpose | Prove who changed or decided what |
| Actors | Auditor, administrator |
| Functional behavior | Records sign-in, definition changes, publishing, runs, task decisions, cancellation, connections and agents |
| Inputs | Actor, action, object, time, request reference |
| Outputs | Searchable audit list |
| Preconditions | Action performed |
| Processing requirements | Most changes and their audit entries are saved in one transaction |
| Business rules | Audit entries contain no secrets and are not editable through the product |
| Data requirements | Audit events |
| Permission requirements | `audit.read` (administrators) |
| Constraints | No export, retention policy or tamper evidence yet |
| Dependencies | C-32 |
| Error conditions | None visible to users |
| Alternative scenarios | Compare audit and run history for one case |
| Acceptance criteria | For any decision in a run, the person and time can be named |
| Implementation status | **Implemented** |

#### C-32 Identity, roles and organization isolation

| Field | Specification |
|---|---|
| Purpose | Keep every organization's processes and data separate and every action authorized |
| Actors | Administrator, all users, services |
| Functional behavior | Signs people in, resolves their organization and role, checks a permission for each operation |
| Inputs | Credentials or verified identity from the account service |
| Outputs | Session with organization, role and permissions |
| Preconditions | Account exists and is a member |
| Processing requirements | Every query is limited to the current organization |
| Business rules | Four roles: administrator, builder, operator, viewer. Records of other organizations are reported as not found |
| Data requirements | Users, memberships, roles, sessions |
| Permission requirements | Role assignment by administrators |
| Constraints | Roles are fixed. There is no permission per workflow or per folder yet |
| Dependencies | None |
| Error conditions | Not signed in, no permission, too many attempts |
| Alternative scenarios | Sign in through the platform's account service |
| Acceptance criteria | Automated tests confirm that one organization cannot read, start or decide work of another |
| Implementation status | **Implemented** |

#### C-33 Outcome reporting

| Field | Specification |
|---|---|
| Purpose | Show whether a process works, not only whether it ran |
| Actors | Process owner, manager, Report Studio |
| Functional behavior | Durations, waiting time, completion, rejection and failure by workflow, version and step |
| Inputs | Execution records, period |
| Outputs | Measures and lists |
| Preconditions | Runs exist |
| Processing requirements | Measures are calculated from execution records with a stated definition |
| Business rules | A measure has one owner and one definition. No personal performance ranking without a stated purpose |
| Data requirements | Run and task history |
| Permission requirements | Reporting permission; organization scope |
| Constraints | The present report screen calculates from simulated data |
| Dependencies | C-30 |
| Error conditions | No data, incomplete period |
| Alternative scenarios | Export records for analysis elsewhere |
| Acceptance criteria | A number in a report can be traced to its runs |
| Implementation status | **Prototype** (simulated data); real measures planned (WP-06, WP-09) |

### 3.10 Application integration and extensibility (I-11)

Workflow Studio is useful only when it can act in the applications where work happens, without absorbing those applications.

#### C-34 Business application integration

| Field | Specification |
|---|---|
| Purpose | Let an application start workflows, supply data, offer actions and show tasks |
| Actors | Application, integrator, CASMIQ |
| Functional behavior | Registers an application, its events, its actions and its identities; exchanges signed messages and authorized calls |
| Inputs | Capability and event description, credentials, mapping |
| Outputs | Connected application with approved triggers and actions |
| Preconditions | Contract agreed and tested on both sides |
| Processing requirements | Versioned contracts, signed messages, duplicate handling, read-back of important results |
| Business rules | The application keeps ownership of its records, rules and permissions. No access to each other's database |
| Data requirements | Identifiers and minimum fields rather than copied records |
| Permission requirements | Application permission for each operation, checked by the application itself |
| Constraints | CASMIQ's current event and identity contracts differ from the platform's proposed ones; an adapter and a user-bound identity are needed (G-06, G-07) |
| Dependencies | C-10, C-15, C-16, C-17 |
| Error conditions | Contract version mismatch, refused operation, missing record, application unavailable |
| Alternative scenarios | Use the application's own built-in automation |
| Acceptance criteria | The application refuses an operation the acting identity may not perform, and the workflow reports it. Domain terms appear only in the connector |
| Implementation status | **Planned** (WP-07). Draft contract exists |

#### C-35 Workflow-to-application publishing

| Field | Specification |
|---|---|
| Purpose | Give business users a simple page for a process, without opening the designer |
| Actors | Designer, business user, requester |
| Functional behavior | Builds pages with forms, lists and status, connects them to workflows, previews and publishes |
| Inputs | Page layout, workflow bindings, access choice |
| Outputs | Published application page |
| Preconditions | A published workflow |
| Processing requirements | Releases of pages are fixed versions like workflows |
| Business rules | A page never holds more authority than its user |
| Data requirements | Application definition and releases |
| Permission requirements | Access per application |
| Constraints | Works in the browser with stored sample data only |
| Dependencies | C-08, C-09 |
| Error conditions | Missing workflow, invalid binding |
| Alternative scenarios | Embed a task in an existing application instead |
| Acceptance criteria | A published page starts a real run and shows its real state |
| Implementation status | **Prototype** (browser only) |

#### C-36 Local execution on a workstation

| Field | Specification |
|---|---|
| Purpose | Run workflows and steps on a person's own Windows computer |
| Actors | Individual user, managed device |
| Functional behavior | A desktop product with its own local journal, supervised programs, and an optional role as a managed worker for the platform |
| Inputs | Workflow, permitted folders and tools |
| Outputs | Local run record, or a result returned to the platform |
| Preconditions | Device and user approved |
| Processing requirements | Local runs are owned by the device; platform runs stay owned by the platform |
| Business rules | Never two orchestrators for one run. A result that is uncertain after an interruption is reconciled, not repeated |
| Data requirements | Local journal, grants |
| Permission requirements | Explicit grants for files and tools |
| Constraints | Separate product and repository. No installer or release |
| Dependencies | C-04, C-16, C-18 |
| Error conditions | Program crashed, device offline, permission refused |
| Alternative scenarios | Use a cloud worker |
| Acceptance criteria | An interrupted run is recovered or reported as uncertain, never silently repeated |
| Implementation status | **In development** (Workflow Desktop) |

## 4. Workflow definition

### 4.1 Representation

The definition format is a versioned JSON document that describes a directed graph of steps. It was chosen after comparing the alternatives below; the full record is decision D-02 in [03, section 10](03-ARCHITECTURE-AND-TECHNOLOGY.md#10-architecture-decisions).

| Alternative | Strength | Why it is not the base format |
|---|---|---|
| Program code | Unlimited expression | Only developers can read, check or change it; hard to analyze safely |
| Diagram-only file | Natural for a canvas | Mixes drawing with logic; a list or an assistant cannot edit it reliably |
| Rule table (event, conditions, actions) | Very easy to understand | Cannot express waiting, several stages or different paths. CASMIQ's automation rules use this form well for short reactions |
| Business process standard (BPMN) | Established notation, many tools | Large vocabulary for the intended users; execution detail still needs product-specific extensions. An export is possible later |
| **Declarative graph in JSON** | Can be checked, compared, versioned and edited in several views | Needs a defined schema and careful evolution. **Selected** |

### 4.2 Content of a definition

| Part | Content | Notes |
|---|---|---|
| Identity | Schema version, key, name, description, business area, owner, time zone, labels | The key is stable, the name may change |
| Trigger | One of manual, form, event, schedule, with its settings | Only manual and API starts execute today |
| Inputs | Schema of the data a run needs | Checked at every start |
| Steps | Key, name, kind and settings | Kinds: trigger, action, human task, approval, condition, delay, checkpoint, end |
| Edges | From, to and the condition of the path | Outcome (success, failure, approved, rejected, timeout), expression, or default |
| Layout | Node positions | No influence on execution |
| Extensions | Prefixed extra fields | Lets a product add information without breaking others |

A shortened example of an approval with two paths:

```json
{
  "schemaVersion": "1",
  "key": "equipment-request",
  "name": "Equipment request",
  "trigger": { "type": "manual" },
  "inputs": { "type": "object", "required": ["item", "amount"],
    "properties": { "item": { "type": "string" }, "amount": { "type": "number", "minimum": 0 } } },
  "start": "needs-approval",
  "steps": [
    { "key": "needs-approval", "name": "Above the limit?", "kind": "condition" },
    { "key": "approve", "name": "Manager decision", "kind": "approval",
      "assignment": { "type": "role", "value": "manager" }, "sla": { "due": "P2D" } },
    { "key": "accepted", "name": "Accepted", "kind": "end" },
    { "key": "declined", "name": "Declined", "kind": "end" }
  ],
  "edges": [
    { "from": "needs-approval", "to": "approve", "when": { "expr": "amount > 5000" } },
    { "from": "needs-approval", "to": "accepted", "when": "default" },
    { "from": "approve", "to": "accepted", "when": "approved" },
    { "from": "approve", "to": "declined", "when": "rejected" },
    { "from": "approve", "to": "declined", "when": "timeout" }
  ]
}
```

*Illustrative definition in the current format. The amount limit is an example, not a recommendation. The role in `assignment` is stored but not yet enforced (G-02).*

### 4.3 Action contract

Every action, present or future, must state the following before it can be registered.

| Property | Question it answers |
|---|---|
| Input schema | What must the workflow provide? |
| Output schema | What can later steps rely on? |
| Side effect | Does it read, create, change, send or delete? |
| Idempotency | What happens if the same call arrives twice? |
| Permission and scope | What authority does it need in the target system? |
| Execution location | Platform, approved remote service, or the customer's environment? |
| Errors | Which failures are temporary, which are permanent? |
| Time limit and retry policy | How long may it take, how often may it be tried? |

The common action families asked for by the product direction, and their status:

| Family | Examples | Status |
|---|---|---|
| Record creation and update | Create a task, change a status | Planned through application adapters (WP-07) |
| Task creation and assignment | Human task, responsible person | Human task implemented; assignment enforcement planned (WP-03) |
| Notifications and communication | In-app notice, email | Design entries exist; no executor |
| Approval requests | Approve, reject, time out | Implemented (service) |
| File operations | Upload to Google Drive | Implemented; live provider requires verification |
| Document and report generation | CSV table report | Implemented for CSV; PDF is described but not executable |
| Data retrieval | Customer records through a customer-hosted agent | Implemented with sample data |
| External service requests | Approved remote endpoints | Planned; disabled today |
| AI service invocation | Classification, extraction, drafting | Planned (WP-08) |

### 4.4 Trigger behavior

| Trigger | Input to the run | Filtering | Authorization | Duplicate handling | Status |
|---|---|---|---|---|---|
| Manual or API | Data checked against the input schema | None | Start permission of the user | Optional duplicate key | Implemented |
| Form | Form fields | Field rules | Per form: organization or public | Submission identifier | Prototype |
| Record change or business event | Event identifiers and minimum data | Expression on event data | Registered source for one organization | Event identifier, one run per event and workflow | Planned |
| Status transition | As a business event with old and new state | From and to state | As above | As above | Planned |
| Schedule | Due time and fixed input | Time zone and calendar | Permission at activation | One start per due time | Planned |
| Webhook from another system | Mapped fields | Source and type | Signature | Message identifier | Planned |
| AI-identified condition | Proposed event with evidence | Rule threshold | Same as a business event, never more | As a business event | Conceptual |

An AI-identified condition is not a separate kind of authority. If MJETHRO-AI recognizes something noteworthy, it may propose an event; a rule or a person decides whether a process starts.

## 5. Non-functional requirements

Targets are proposals until an owner accepts them. "Today" describes the source baseline, not production behavior. No performance or load test has been run.

| ID | Quality | Requirement | Today | Validation |
|---|---|---|---|---|
| N-01 | Reliability | An accepted start is executed or visibly waiting; never lost | Implemented and tested with an unavailable engine | Fault injection |
| N-02 | Execution consistency | One transition is recorded once, also after a crash | Implemented and tested with forced worker termination | Restart tests |
| N-03 | Recoverability | Service restart needs no manual repair of running work | Implemented for worker restarts; restore from backup not tested | Restore exercise |
| N-04 | Performance | Time from start request to first step under an agreed limit | **Not measured** | Load test, percentiles |
| N-05 | Scalability | Workers can be added without changing definitions | Design supports it; not tested | Concurrent run test |
| N-06 | Security | Every operation is authorized at the service, not only on the screen | Implemented per role; per-task and per-workflow rules missing | Negative tests |
| N-07 | Privacy | Minimum personal data in runs; defined retention | No retention policy | Data inventory, deletion test |
| N-08 | Maintainability | One interpreter, typed contracts, tested changes | Contract and service tests in continuous integration | Change review |
| N-09 | Extensibility | A new action needs no engine change | Implemented through manifests for built-in actions | Third-party connector trial |
| N-10 | Accessibility | Keyboard use, labels, contrast, no meaning by color alone; WCAG 2.2 AA as the proposed target | Labels and keyboard paths exist; no full audit | Audit with assistive technology |
| N-11 | Usability | A trained process owner builds a three-step approval without help | Not tested with users | Moderated test |
| N-12 | Compatibility | Current desktop browsers, tablet and phone layouts; older definitions stay readable | Automated layout checks at three widths | Browser matrix |
| N-13 | Resource efficiency | Waiting work holds no process or connection | Implemented by design of the engine | Measure idle runs |
| N-14 | Auditability | For every run: version, starter, steps, decisions and errors | Implemented; condition values not recorded | Audit walkthrough |
| N-15 | Availability | Agreed service level with backup and monitoring | Not established | Operations readiness review |

## 6. Interaction design

The screenshots in this section are authentic captures of the Studio at source revision `0ad0f49`, running locally with built-in sample data. In this mode, runs, tasks and approvals are **simulated in the browser**. Provenance is listed in [assets/screenshots](assets/screenshots/README.md).

### 6.1 Creating and shaping a workflow

A user starts from a template, a duplicate or an empty workflow. The step list is the default view for occasional authors. The left side offers the action library, the center shows the process and the right side holds the inspector for the selected step.

![Workflow Builder with step list, action library and step inspector](assets/screenshots/studio-step-builder.png)

*Actual product screenshot, sample data. The "Simulation outcome" field belongs to the browser simulation.*

The canvas shows the same process as a graph. Selecting a node opens the same inspector. Ports connect steps, and automatic layout tidies the graph.

![Visual Designer canvas](assets/screenshots/studio-visual-designer.png)

*Actual product screenshot, sample data.*

### 6.2 Node, rule and action configuration

| Task | Present experience | Required improvement |
|---|---|---|
| Configure a step | Name, assignee, deadline, inputs, connections | Forms generated from the action's schema, with help and examples |
| Choose data from earlier steps | Typed expression | Data picker that lists available fields and their types |
| Define a rule | Outcome or expression on a connection | Condition builder with field, operator and value; test with sample data; plain-language summary |
| Choose an action | Searchable library with categories | Show side effect, permission and connection need before adding |
| Choose a connection | Warning when missing | Create and test a connection without leaving the editor |

![Action Marketplace](assets/screenshots/studio-action-marketplace.png)

*Actual product screenshot. The marketplace lists design-time actions; most have no executor yet (G-04).*

### 6.3 Validation, testing and publishing

- **Validation** shows a list of problems. Each entry names the step and leads to it. Errors and warnings are visually distinct and also differ by text.
- **Testing** today is a browser simulation in which the author chooses the outcome of each step. It checks paths, not data or connections, and must be labeled as simulation. The target is a dry run with sample input that shows the evaluated conditions and the calls that *would* be made, without making them.
- **Publishing** creates a numbered version. The confirmation should state what changed since the last version, which connections are used, who will receive tasks and what happens to running work. The comparison is planned (C-07).
- **Activation** is a separate idea from publishing: a published version can start runs, an active trigger starts them by itself. Because automatic triggers do not run yet, activation does not exist yet either.

### 6.4 Monitoring

The monitor answers three questions in order: what needs attention, what happened in this run, and what can I do about it. Run history on the left, the step log in the middle, details on the right.

![Execution Monitor](assets/screenshots/studio-execution-monitor.png)

*Actual product screenshot. The runs shown are simulated in the browser. The service records real runs, but this screen does not display them yet (G-03).*

### 6.5 Approvals

An approver is rarely a workflow specialist. The request must stand on its own: what is asked, by whom, on which record, what happens on approval and rejection, and by when.

![Approvals screen](assets/screenshots/studio-approvals.png)

*Actual product screenshot, simulated data. The context listed above is a requirement and is not yet shown.*

On a phone, navigation moves to a bottom bar and the content uses one column.

<img src="assets/screenshots/studio-step-builder-phone.png" alt="Step builder on a phone-sized screen" width="320">

*Actual product screenshot at phone width, sample data.*

### 6.6 Errors and administration

| Situation | Required behavior |
|---|---|
| Someone else changed the draft | Say so, keep the user's text, offer to reload or compare |
| Service not reachable | Keep the edit, show "not saved", allow retry |
| Step failed | Readable cause, stable code, failed step, next possible action |
| No permission | Say which permission is missing, not that the object is broken |
| Connection expired | Name the connection and who can renew it |
| Nothing to show | Explain what will appear here and how to begin |

Administrators manage members, roles, connectors, connections and customer-hosted agents. Connections and connectors use the service; the member administration screen is still a prototype.

### 6.7 Templates

![Workflow templates](assets/screenshots/studio-templates.png)

*Actual product screenshot. Five example templates: request review, purchase request, employee onboarding, service intake and real estate lead onboarding.*

## 7. Domain and execution model

```mermaid
erDiagram
    ORGANIZATION ||--o{ WORKFLOW : owns
    TEMPLATE |o--o{ WORKFLOW : "is copied into"
    WORKFLOW ||--o{ DRAFT_REVISION : "has history of"
    WORKFLOW ||--o{ WORKFLOW_VERSION : publishes
    WORKFLOW_VERSION ||--|| TRIGGER : contains
    WORKFLOW_VERSION ||--|{ NODE : contains
    WORKFLOW_VERSION ||--o{ CONNECTION_EDGE : contains
    CONNECTION_EDGE |o--o| CONDITION : "may carry"
    NODE }o--o| ACTION_VERSION : "locks"
    WORKFLOW_VERSION ||--o{ INSTANCE : "is executed as"
    BUSINESS_EVENT |o--o{ INSTANCE : "may start"
    INSTANCE ||--|| EXECUTION_CONTEXT : carries
    INSTANCE ||--o{ EXECUTION_STEP : records
    INSTANCE ||--o{ TASK_OR_APPROVAL : "waits for"
    INSTANCE ||--o{ ARTIFACT : produces
    INSTANCE ||--o| EXECUTION_RESULT : "ends with"
```

*Conceptual model. A connection between steps is drawn as CONNECTION_EDGE to avoid confusion with an external account connection. Business events are planned; the other entities exist in the platform.*

| Entity | Meaning | Owner | Lifecycle | Status |
|---|---|---|---|---|
| Workflow definition | The editable description of a process | Organization, with a named process owner | Draft, validated, published, retired; can be archived | Implemented |
| Workflow version | A published, unchangeable copy with its action lock | Organization | Published, retired | Implemented |
| Node (step) | One unit of the process | Definition | As the definition | Implemented |
| Connection (edge) | A permitted path between steps | Definition | As the definition | Implemented |
| Trigger | The start rule | Definition | Defined; activation is planned | Partly |
| Condition | A deterministic test on run data | Definition | As the definition | Implemented |
| Action | A registered operation with a contract | Connector publisher | Active, deprecated, revoked | Implemented |
| Workflow instance (run) | One execution of one version | Organization | Queued, running, waiting, completed, failed, cancelled | Implemented |
| Execution context | Input and step results available to a run | Instance | Grows during the run | Implemented |
| Execution step | A recorded transition of one step | Instance | Started, waiting, completed, failed, cancelled | Implemented |
| Task or approval request | Work or a decision for a person | Instance; assignee responsible | Open, completed, expired | Implemented |
| Execution event | A record of something that happened, for other systems | Workflow Studio | Recorded, delivered | Planned |
| Workflow template | A reusable starting point | Publisher or organization | Draft, published, withdrawn | Prototype |
| Execution result | Final state with output or error | Instance | Final | Implemented |

### Mapping to CASMIQ terms

CASMIQ has its own objects with similar names. They are not the same thing and must not be merged.

| Workflow Studio | Closest CASMIQ concept | Difference |
|---|---|---|
| Workflow version | Published automation rule version | A rule is one event, conditions and a list of actions; a workflow can wait, branch and have several stages |
| Instance | Automation run | A CASMIQ run completes quickly and does not wait for people |
| Human task | CRM task | A CRM task is a business record with its own meaning; a workflow task is a step waiting for an answer |
| Approval request | Record approval or operational request step | CASMIQ approvals belong to the CRM and protect CRM records |
| Business event | Domain event | CASMIQ is the authority for its events; Workflow Studio would subscribe |

## 8. Practical use cases

The scenarios are illustrations for design and validation. None runs across CASMIQ and Workflow Studio today. Where CASMIQ already offers a built-in function, the scenario says so, because a workflow is only worth adding when it does something the built-in function cannot.

### S-01 Automated lead assignment

| Field | Specification |
|---|---|
| Problem | Inquiries wait because nobody knows who should take them, or the same people always get them |
| Actors | Sales manager, sales agent, CASMIQ |
| Inputs | New inquiry, source, area, availability |
| Expected behavior | Check required data; choose a candidate by the organization's rule; ask CASMIQ to assign; confirm that the assignment was made; fall back to the manager when nobody fits |
| Outputs | Responsible person; assignment record in CASMIQ; run history |
| Intended benefits | Shorter unassigned time and a visible reason for each choice |
| Limitations | Assignment authority stays in CASMIQ. Fairness rules need a business decision |
| Implementation status | CASMIQ has built-in routing rules. A Workflow Studio version is **Planned** (C-10, C-34) and is useful mainly when assignment needs several stages |

### S-02 Customer follow-up reminders

| Field | Specification |
|---|---|
| Problem | Promised follow-ups are forgotten after a busy day |
| Actors | Sales agent, sales manager |
| Inputs | Lead, last activity, agreed follow-up period |
| Expected behavior | Wait for the period; check in CASMIQ whether an activity happened; stop if it did; otherwise remind the agent, then the manager |
| Outputs | Reminder; escalation; reason for stopping |
| Intended benefits | Fewer silent leads without extra lists |
| Limitations | Reminders can become noise; limits and quiet hours are needed. No message goes to the customer automatically |
| Implementation status | CASMIQ has built-in reminders and follow-up sequences. The multi-stage version is **Planned**. See [scenario A](04-PROCESS-AND-DESIGN-FLOWS.md#91-scenario-a-automated-customer-follow-up) |

### S-03 Escalation of unattended inquiries

| Field | Specification |
|---|---|
| Problem | An inquiry that nobody opened is lost without anyone deciding to lose it |
| Actors | Team lead, manager |
| Inputs | Inquiry without a claim, elapsed time, business hours |
| Expected behavior | After a first limit notify the group; after a second limit create a task for the team lead; after a third inform the manager with the history so far |
| Outputs | Escalation record, assigned person |
| Intended benefits | Responsibility becomes explicit |
| Limitations | Needs a business calendar, which does not exist yet (C-21) |
| Implementation status | CASMIQ has a built-in reminder for unclaimed leads. Staged escalation in Workflow Studio is **Planned** (C-27) |

### S-04 Operational request approval

| Field | Specification |
|---|---|
| Problem | Requests are agreed in chat, and nobody can later show who approved what |
| Actors | Requester, approver, finance or operations |
| Inputs | Request type, amount, reason, attachment |
| Expected behavior | Validate; choose the approver by type and amount; wait; follow the approved, rejected or returned path; carry out the result; inform the requester |
| Outputs | Decision with person, time and reason; executed result |
| Intended benefits | Traceable decisions and fewer status questions |
| Limitations | Amount limits and substitutes must be maintained by the organization |
| Implementation status | Approval steps are **Implemented** in the engine; approver selection is **Planned**. CASMIQ has its own built-in request approvals. See [scenario C](04-PROCESS-AND-DESIGN-FLOWS.md#93-scenario-c-operational-request-approval) |

### S-05 Customer appointment coordination

| Field | Specification |
|---|---|
| Problem | A visit fails because one of three people did not confirm |
| Actors | Agent, customer, property contact, driver or assistant |
| Inputs | Preferred times, place, participants |
| Expected behavior | Create confirmations for each participant; wait; remind once; when one declines, return to scheduling; inform everyone when complete |
| Outputs | Confirmed appointment or a clear open point |
| Intended benefits | Fewer failed visits and less telephone coordination |
| Limitations | Parallel confirmations need C-14. Calendar access needs its own connection and consent |
| Implementation status | **Planned**; sequential confirmations could be modeled with today's human tasks |

### S-06 AI-assisted inquiry classification

| Field | Specification |
|---|---|
| Problem | Free-text inquiries in mixed languages must be read and sorted by hand |
| Actors | Intake staff, MJETHRO-AI, sales agent |
| Inputs | Message text, permitted context, list of categories |
| Expected behavior | Ask MJETHRO-AI for category, details and evidence in a fixed structure; validate; apply rules; send unclear cases to a person; suggest the next step |
| Outputs | Checked classification with source text; task or proposal |
| Intended benefits | Less sorting work and quicker routing of urgent cases |
| Limitations | Accuracy is unmeasured; a wrong category must be easy to correct. Personal data must be minimized |
| Implementation status | **Planned** (C-29). See [scenario B](04-PROCESS-AND-DESIGN-FLOWS.md#92-scenario-b-ai-assisted-inquiry-processing) |

### S-07 Document processing

| Field | Specification |
|---|---|
| Problem | Incoming documents are filed late or with the wrong record |
| Actors | Office staff, reviewer |
| Inputs | File, expected document type, related record |
| Expected behavior | Check type and size; extract fields; compare with the record; send differences to a person; store the file; record the result |
| Outputs | Filed document, checked fields, list of differences |
| Intended benefits | Less retyping and fewer missing documents |
| Limitations | Extraction needs an AI or recognition service. Sensitive documents need strict access and retention rules |
| Implementation status | **Planned**. Storing a generated file in Google Drive is **Implemented** as an action; extraction is not |

### S-08 Employee onboarding

| Field | Specification |
|---|---|
| Problem | New staff wait for accounts, equipment and instructions because each step depends on memory |
| Actors | Human resources, team lead, IT, new employee |
| Inputs | Name, role, start date, location |
| Expected behavior | Create tasks for each responsible person, wait for completion, remind before the start date, finish with a confirmation by the team lead |
| Outputs | Completed checklist with dates and names |
| Intended benefits | The same quality for every new employee, visible open points |
| Limitations | Sequential today; parallel task groups need C-14. Personal data needs access limits |
| Implementation status | A template exists as a **Prototype**. Human tasks are **Implemented** in the engine |

### S-09 Service request management

| Field | Specification |
|---|---|
| Problem | Requests arrive through many channels and disappear |
| Actors | Customer or employee, service staff, supervisor |
| Inputs | Form data, category, urgency |
| Expected behavior | Check, classify by rule, assign, wait for the result, escalate late work, ask the requester to confirm |
| Outputs | Closed request with history and duration |
| Intended benefits | Predictable handling and a measurable response time |
| Limitations | Needs the form trigger and assignment rules |
| Implementation status | A template exists as a **Prototype**. End-to-end operation is **Planned** (WP-02, WP-03) |

### S-10 Multi-stage organizational approval

| Field | Specification |
|---|---|
| Problem | Large commitments need several opinions, and one absence stops everything |
| Actors | Requester, department head, finance, director, substitutes |
| Inputs | Proposal, amount, budget, supporting documents |
| Expected behavior | Determine the required stages by rule; run them in order; skip stages that do not apply; use a substitute during absence; stop on rejection with a reason; allow a corrected resubmission as a new run |
| Outputs | Complete decision chain for one proposal |
| Intended benefits | Consistent levels of control and no hidden bypass |
| Limitations | Skipping or combining stages is a policy decision, not a technical shortcut |
| Implementation status | Several approval steps in sequence are **Implemented** in the engine. Approver rules, limits and substitutes are **Planned** (WP-03) |
