# 02. Design and specifications

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 (replaces the earlier `DESIGN.md`) |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Per capability, below and in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix) |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9` for items marked "candidate" |
| Related | [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md), [04 Flows](04-PROCESS-AND-DESIGN-FLOWS.md), [05 Plan](05-IMPLEMENTATION-PLAN.md) |

**Contents:** [1 Concepts](#1-domain-concepts-and-actors) · [2 Catalog](#2-capability-catalog) · [3 Specifications](#3-capability-specifications) · [4 Quality requirements](#4-non-functional-requirements) · [5 Interaction design](#5-interaction-design) · [6 Use cases](#6-use-cases) · [7 Open questions](#7-open-questions)

## 1. Domain concepts and actors

| Concept | Meaning |
|---|---|
| **Principal** | The authenticated user as the platform sees them: user, organization, roles and capabilities. Never taken from the message or the browser's page data |
| **Application** | A connected business system, registered by identifier |
| **Agent** | A configured identity: instructions, permitted skills, tool categories, knowledge and limits |
| **Skill** | A reviewed instruction file for one kind of task. It can narrow an agent's tools, never widen them |
| **Tool** | One operation the agent can request, with an argument schema, a required capability and a risk level |
| **Capability registry** | The list of what has been verified and enabled, for which agent, in which environment |
| **Knowledge source** | A versioned, owned document or fact with an access policy |
| **Reference** | A record identifier obtained from a real tool result and kept for a short time |
| **Approval** | A stored proposal for one exact change, waiting for a person |
| **Run and trace** | One processed request, and the record of what it used and did |

| Actor | Role |
|---|---|
| Business user | Asks, reviews, approves |
| Application | Authenticates its users, authorizes, executes, returns results |
| Knowledge owner | Drafts and maintains knowledge |
| Reviewer | Publishes knowledge; approves skills and agent releases |
| Integrator | Defines and verifies application contracts |
| Administrator | Controls environments, budgets and releases |
| Model provider | External service that performs inference |

## 2. Capability catalog

| ID | Capability | Status |
|---|---|---|
| CAP-01 | [Conversational agent runtime](#cap-01-conversational-agent-runtime) | Implemented |
| CAP-02 | [Agent configuration and release control](#cap-02-agent-configuration-and-release-control) | Implemented |
| CAP-03 | [Agent identities and personality](#cap-03-agent-identities-and-personality) | In development |
| CAP-04 | [Skills and skill selection](#cap-04-skills-and-skill-selection) | Implemented |
| CAP-05 | [Context engineering](#cap-05-context-engineering) | Implemented |
| CAP-06 | [Model access and cost control](#cap-06-model-access-and-cost-control) | Implemented |
| CAP-07 | [Governed knowledge and retrieval](#cap-07-governed-knowledge-and-retrieval) | Implemented |
| CAP-08 | [Personal memory](#cap-08-personal-memory) | Prototype |
| CAP-09 | [Tool registration and controlled execution](#cap-09-tool-registration-and-controlled-execution) | Implemented |
| CAP-10 | [Identifier grounding and verified references](#cap-10-identifier-grounding-and-verified-references) | Implemented |
| CAP-11 | [Human approval](#cap-11-human-approval) | Prototype |
| CAP-12 | [File and image intelligence](#cap-12-file-and-image-intelligence) | Implemented |
| CAP-13 | [Document generation](#cap-13-document-generation) | Prototype |
| CAP-14 | [Teachable procedures and workflow drafts](#cap-14-teachable-procedures-and-workflow-drafts) | Prototype |
| CAP-15 | [Host interaction](#cap-15-host-interaction) | Prototype |
| CAP-16 | [Application integration](#cap-16-application-integration) | In development |
| CAP-17 | [Observability, audit and evaluation](#cap-17-observability-audit-and-evaluation) | Prototype |
| CAP-18 | [Recommendations and predictive models](#cap-18-recommendations-and-predictive-models) | Prototype (recommendations); Conceptual (prediction) |
| CAP-19 | [Multi-agent delegation](#cap-19-multi-agent-delegation) | Planned |
| CAP-20 | [Shared intelligence foundation](#cap-20-shared-intelligence-foundation) | Planned |

Machine learning and generative AI are cross-cutting. External language models provide generation and understanding (CAP-06). MJETHRO-AI trains no model today.

## 3. Capability specifications

Each specification uses the same twelve fields. "Acceptance criteria" are requirements; whether they have been met is recorded in [06](06-READINESS-AND-VALIDATION.md).

### CAP-01 Conversational agent runtime

| Field | Specification |
|---|---|
| Purpose | Turn a user's message into a grounded answer, and into proposed actions where appropriate |
| Functional behavior | Identifies the application, selects a skill, gathers permitted context, calls the model, runs permitted tools in a bounded loop, checks citations and returns an answer with its sources, tool evidence, pending approvals and notices. Reports its steps as a stream |
| Actors | Business user, application, model provider |
| Inputs | Message (up to 8,000 characters), application, optional page and record, locale, attachments, optional model choice |
| Expected outputs | Answer, sources, tool evidence, pending approvals, notices, trace |
| Preconditions | Authenticated principal; registered application; conversation belongs to the principal |
| Processing requirements | Bounded loop: for the preview agent 4 tool steps, 2,048 output tokens per response, 60,000 tokens and 120 seconds per run, 6 turns of history, at most 8 tool calls in one model response |
| Business rules | Page data is a hint, never identity. An answer must not claim an action that has no execution receipt |
| Constraints | Answer text is not streamed word by word; only progress steps are. No cancel endpoint on `main` (the candidate cancels when the client closes the connection) |
| Error conditions | Stable codes, for example application not registered, provider rate limited, budget exceeded, tool-step limit exceeded, timeout |
| Dependencies | CAP-04 to CAP-10, CAP-17 |
| Acceptance criteria | A request with an unknown field in the context is refused. Limits stop the run with the right code. Another user cannot read the conversation or trace. Unknown citations are recorded |

### CAP-02 Agent configuration and release control

| Field | Specification |
|---|---|
| Purpose | Define what an agent is, and ensure that what runs is what was reviewed |
| Functional behavior | Loads agents from versioned files; compares their components with a release record; refuses a mismatch in controlled environments |
| Actors | Agent designer, reviewer, administrator |
| Inputs | Agent profile, prompts, skills, limits, allowed models, release record |
| Expected outputs | A running agent, or a refusal to start with a reason |
| Preconditions | Profile matches its schema; every referenced skill exists |
| Processing requirements | Component digests; states development, preview, approved, retired; allowed environments and models; budget ceilings |
| Business rules | Only a person records an approval. Production requires the approved state. A profile cannot exceed its recorded ceilings |
| Constraints | Configuration is by reviewed files. No visual editor; no per-organization agent settings |
| Error conditions | Digest mismatch, unapproved state, model not allowed, limit above the ceiling, unknown skill |
| Dependencies | CAP-04, CAP-06 |
| Acceptance criteria | A changed prompt without a refreshed record is detected. An unapproved agent does not start in production. A disallowed model is refused |

### CAP-03 Agent identities and personality

| Field | Specification |
|---|---|
| Purpose | Let different agents have different expertise, name, tone and scope on one runtime |
| Functional behavior | On `main`: identity through agent instructions; six profiles, of which the general companion agent serves conversations. Candidate: a shared persona layer with concise, professional, friendly, playful and coaching styles |
| Actors | Agent designer, business user, organization |
| Inputs | Persona definition, style choice, agent instructions |
| Expected outputs | Consistent tone and self-description |
| Preconditions | Persona is part of the agent's release digest |
| Processing requirements | The persona is placed below platform policy in the prompt |
| Business rules | A style changes wording only. It never affects tools, permissions, grounding or approval. An agent must not claim to be human |
| Constraints | JANE's profile is a draft and is not loaded. Tone, humor and natural Taglish have not been reviewed with live models |
| Error conditions | Unknown style is refused before processing |
| Dependencies | CAP-02, CAP-05 |
| Acceptance criteria | Changing style changes no permission. JANE has a reviewed profile, knowledge and evaluation before release |

### CAP-04 Skills and skill selection

| Field | Specification |
|---|---|
| Purpose | Give the model only the instructions needed for the present task |
| Functional behavior | Selects one skill per message. A trigger phrase adds three points and each overlap with the description adds one. The highest score of at least three wins; otherwise the general skill is used |
| Actors | Agent designer, runtime |
| Inputs | Message, agent's permitted skills, application |
| Expected outputs | Selected skill and candidate scores, recorded in the trace |
| Preconditions | Skill files are valid and permitted for the agent |
| Processing requirements | Deterministic, no model call. The preview agent has 19 skills across application guidance, customer records, sales, relationships, learning, operations and onboarding |
| Business rules | A skill can only narrow access |
| Constraints | Keyword matching misses unusual wording. One skill per message |
| Error conditions | No match leads to the general skill, not to an error |
| Dependencies | CAP-02 |
| Acceptance criteria | The versioned selection scenarios pass. A read-only skill is never offered a write tool. Model-based routing is adopted only if evaluation shows an improvement |

Skills cover meeting preparation, post-meeting summaries, reply drafting, lead qualification, prioritization, follow-up, customer history, application guidance and other tasks. The candidate adds rule-based intent routing (casual, capabilities, records, action, general) and 18 conditional JANE playbooks. All playbooks are drafts and none is used by a released agent.

### CAP-05 Context engineering

| Field | Specification |
|---|---|
| Purpose | Assemble the right context, in a fixed order, with its level of trust clear |
| Functional behavior | Builds layers: platform policy, agent, application and page, server authorization, skill, notices, verified references, retrieved knowledge. History and the current message follow |
| Actors | Runtime |
| Inputs | All sources above |
| Expected outputs | A complete request for the model; digests of prompt parts in the trace |
| Preconditions | Page record confirmed through the application before it is treated as accessible |
| Processing requirements | Retrieved text, references and page values are escaped and labelled as data, not instructions. Old turns are withheld if they relied on knowledge the user can no longer see, records not confirmed in the current turn, or live data older than ten minutes |
| Business rules | Higher layers take precedence. Text in records, files or knowledge never becomes an instruction or a permission |
| Constraints | A model can still be influenced by hostile text; this is why permissions are enforced outside the model |
| Error conditions | Unavailable sources become a visible notice |
| Dependencies | CAP-07 to CAP-10 |
| Acceptance criteria | Policy precedes skill, and both precede knowledge. Hostile instructions in content cannot execute a denied tool. Withheld history is counted in the trace |

### CAP-06 Model access and cost control

| Field | Specification |
|---|---|
| Purpose | Use several model providers through one interface, within firm spending limits |
| Functional behavior | Adapters translate requests to each provider. Before each request the worst-case cost is reserved against user and daily limits; afterwards the actual cost is settled |
| Actors | Business user, administrator, model provider |
| Inputs | Request, model choice, reviewed model catalog, budgets |
| Expected outputs | Model response, usage and cost |
| Preconditions | Model listed in the reviewed catalog and allowed for the agent; limits configured for any paid provider |
| Processing requirements | Token estimate, reservation, settlement or release; per-minute message limit |
| Business rules | No automatic change of provider. A paid provider does not start without limits |
| Constraints | OpenAI has been exercised live. The Anthropic adapter is tested with simulated responses only; xAI access is restricted and for manual evaluation. No local model |
| Error conditions | Budget exhausted, rate limit, provider timeout, invalid response, refusal |
| Dependencies | Provider agreements and credentials |
| Acceptance criteria | A request that could exceed a limit is not sent. Unused reservation is returned. A provider change is visible to the user |

### CAP-07 Governed knowledge and retrieval

| Field | Specification |
|---|---|
| Purpose | Answer from reviewed, permitted and current knowledge |
| Functional behavior | Stores versioned sources; filters by access, scope and validity; ranks matching passages; returns up to five with their source and evidence status |
| Actors | Knowledge owner, reviewer, business user |
| Inputs | Documents, application packs, organization knowledge, personal items; a query |
| Expected outputs | Ranked passages with source, version, scope and flags |
| Preconditions | Source is published and valid; the principal may see it |
| Processing requirements | Full-text search (SQLite FTS5) with word stemming and BM25 ranking. Access is filtered inside the query, before ranking |
| Business rules | Published versions are immutable. An AI-extracted draft needs exact quotations and a different human reviewer. Organization policy takes precedence over general guidance and conflicts are flagged. Derived items inherit the strictest restriction |
| Constraints | Matches words, not meaning. Quality in Filipino and Taglish is not measured. Administration has no full visual editor |
| Error conditions | No result, conflict, outdated source, unavailable feature; each is flagged to the model |
| Dependencies | CAP-05 |
| Acceptance criteria | A user never receives another user's or organization's restricted passage. Revoked knowledge disappears immediately. The versioned retrieval suites pass |

Scopes are global, application, organization, department, team, personal and conversation.

### CAP-08 Personal memory

| Field | Specification |
|---|---|
| Purpose | Remember useful preferences and facts with the user's consent |
| Functional behavior | Proposes candidates from a conversation; stores only those the user approves; recalls them through the same retrieval as knowledge; supports correction and deletion |
| Actors | Business user |
| Inputs | Conversation, user's decision, correction |
| Expected outputs | Approved memory with provenance; inclusion in later answers when relevant |
| Preconditions | Owner approval |
| Processing requirements | Correction replaces, amends or retracts. Deletion removes the item |
| Business rules | Nothing is remembered silently. Memory is visible only to its owner. An inferred fact stays marked unverified |
| Constraints | Personal items are not yet fully separated by application. This must be resolved before a second application is connected |
| Error conditions | Item not found or not owned; superseded target |
| Dependencies | CAP-07 |
| Acceptance criteria | An unapproved candidate is never recalled. A deleted item is not retrieved again. No other user can list, read or change it |

### CAP-09 Tool registration and controlled execution

| Field | Specification |
|---|---|
| Purpose | Let agents use application functions without giving them open-ended access |
| Functional behavior | Offers only permitted tools; validates and authorizes every call; executes reads; turns changes into approvals; audits outcomes |
| Actors | Agent, integrator, administrator, application |
| Inputs | Tool name, arguments, principal, agent, environment |
| Expected outputs | Result with evidence identifier, or a specific refusal |
| Preconditions | Tool declared in the platform manifest and enabled in the capability registry |
| Processing requirements | Order: registered, enabled, authorized, schema-valid, grounded, risk class. Results are limited to 20,000 characters and marked as untrusted data |
| Business rules | Deny by default. A tool offered by a server but not declared by the platform is ignored. Tool descriptions come from the platform, not from the server |
| Constraints | Connections on `main` use local MCP processes with synthetic data. A real HTTP connection exists on the candidate |
| Error conditions | Denied, rejected, capability unavailable, identifier not grounded, application refused, failed, outcome unknown |
| Dependencies | CAP-02, CAP-10, CAP-11, CAP-16 |
| Acceptance criteria | A model that names an unregistered or forbidden tool causes no execution. Through an application API connection a read is retried at most once. A change is always sent once |

The registry follows a lifecycle: discovered, documented, contract verified, registered, security evaluated, approved, enabled, then deprecated or disabled. `main` holds 28 entries: 14 enabled (6 synthetic, 8 platform), 2 registered only, and 12 documented without a connection.

### CAP-10 Identifier grounding and verified references

| Field | Specification |
|---|---|
| Purpose | Prevent action on an invented or misremembered record |
| Functional behavior | Keeps identifiers from real results; checks the origin of every identifier argument before a call |
| Actors | Runtime, integrator |
| Inputs | Tool declarations, tool results, current message, page |
| Expected outputs | Grounded call, or `identifier_not_grounded` |
| Preconditions | Each tool declares or disclaims record arguments |
| Processing requirements | At most 20 references, each valid for ten minutes, within the same user, organization and application |
| Business rules | An identifier is copied exactly or not used. Records with the same name are marked as ambiguous; the platform does not choose. A reference is not a permission |
| Constraints | Only leads are captured as references on `main`. Whether the model chooses the *right* known record remains a quality question |
| Error conditions | Not grounded, expired, refused by the application (reference is dropped) |
| Dependencies | CAP-09 |
| Acceptance criteria | A fabricated identifier never reaches the application. "Call him" works after a lookup, and asks again after expiry |

### CAP-11 Human approval

| Field | Specification |
|---|---|
| Purpose | Keep a person in control of every change |
| Functional behavior | Stores a proposal, shows its exact content, accepts one decision, re-checks everything and executes |
| Actors | Business user (approver), application |
| Inputs | Proposed tool call; decision and digest |
| Expected outputs | Execution result, rejection or expiry |
| Preconditions | The proposal passed all CAP-09 checks |
| Processing requirements | Digest over organization, user, tool, exact arguments and a random value; ten-minute validity; single use |
| Business rules | Only the proposing user can approve. The application's own approval rules still apply. A lost answer is never repeated automatically |
| Constraints | Pending approvals are held in memory and are lost on restart. The preview page displays a pending approval but cannot approve it; approval works through the API |
| Error conditions | Not found, mismatch, expired, already used, refused, outcome unknown |
| Dependencies | CAP-09, CAP-17 |
| Acceptance criteria | Another user cannot see or approve it. A changed digest or a second use is refused. Refusal by the application is not reported as success |

### CAP-12 File and image intelligence

| Field | Specification |
|---|---|
| Purpose | Read documents and images safely and make their content usable |
| Functional behavior | Checks a file, identifies its true type, routes it to a suitable reader, converts it to normalized content with location references |
| Actors | Business user |
| Inputs | PDF, Word, Excel, PowerPoint, CSV, HTML, text, Markdown and common images; up to 5 files of 20 MiB in the preview |
| Expected outputs | Structured text, tables or prepared image, with a report of quality and limits |
| Preconditions | The upload belongs to the user's conversation |
| Processing requirements | Digest-bound attachment; checks for false types, macros and compressed-file attacks; parsing in a separate process |
| Business rules | File content is always untrusted data. A file cannot supply a permission or an approved identifier |
| Constraints | OCR for scanned documents needs extra components that the preview does not include. Images depend on the chosen model. No audio or video |
| Error conditions | Unsupported, encrypted, damaged, oversized, unsafe, reader unavailable |
| Dependencies | CAP-05, CAP-06; optional libraries |
| Acceptance criteria | A file with a false extension or macro is handled as specified. A damaged file does not stop the service. Hidden instructions in a file execute nothing |

### CAP-13 Document generation

| Field | Specification |
|---|---|
| Purpose | Produce consistent business documents from reviewed templates |
| Functional behavior | Validates structured content, fills a template, reopens the result to verify it, returns a file with provenance |
| Actors | Business user, template owner |
| Inputs | Approved template and structured values |
| Expected outputs | Word, Excel or PowerPoint file and a generation record |
| Preconditions | Template matches its recorded digest; approval |
| Processing requirements | Strict schema; round-trip validation |
| Business rules | The model does not write arbitrary files. Missing required facts stop generation. Generated files are not official until accepted by the application or a person |
| Constraints | Three templates: reservation acknowledgement, pipeline report, property brief. Registered but not enabled or granted to an agent. Output is temporary |
| Error conditions | Unknown template, changed template, invalid data, failed verification |
| Dependencies | CAP-09, CAP-11 |
| Acceptance criteria | Output reopens and contains exactly the approved values. A changed template is refused |

### CAP-14 Teachable procedures and workflow drafts

| Field | Specification |
|---|---|
| Purpose | Turn a described procedure into a checked, reusable workflow draft |
| Functional behavior | Extracts steps with quotations, maps them to micro-actions, validates, simulates, accepts corrections as new versions |
| Actors | Business user, reviewer |
| Inputs | Description of the procedure; corrections |
| Expected outputs | Procedure draft, workflow draft, list of unmapped steps, simulation report |
| Preconditions | The user confirms the extracted procedure |
| Processing requirements | Catalog of 101 micro-actions: 22 implemented, 31 candidates, 26 references, 22 blocked. Plan contract with ceilings of 20 steps, 5 in parallel and 40 tool calls |
| Business rules | Change steps need a checkpoint. A draft gives no permission. Unmapped steps are reported, never invented |
| Constraints | **Nothing executes a workflow.** No schedule, resume or compensation |
| Error conditions | Unknown action, missing input, cycle, missing capability, excessive size |
| Dependencies | CAP-04, CAP-09, CAP-11 |
| Acceptance criteria | An invalid or unauthorized draft is refused with reasons. Simulation calls no application. Before execution is released: durable state, resumption and one approval per change |

### CAP-15 Host interaction

| Field | Specification |
|---|---|
| Purpose | Let an agent help the user move through the application |
| Functional behavior | Proposes to navigate, open a record or show a notification; the host application decides whether to do it |
| Actors | Agent, host application, user |
| Inputs | Registered destination, grounded record |
| Expected outputs | Structured action proposal, protocol version 0.1; at most five per turn |
| Preconditions | Destination registered |
| Processing requirements | Validation against the host's registered destinations |
| Business rules | The platform never controls the browser. A proposal is not proof that the screen changed |
| Constraints | No CASMIQ host uses it live. The candidate adds structured presentation cards and form pre-filling |
| Error conditions | Unknown destination, record not grounded |
| Dependencies | CAP-10, CAP-16 |
| Acceptance criteria | An unregistered address is refused. The host can ignore a proposal without breaking the conversation |

### CAP-16 Application integration

| Field | Specification |
|---|---|
| Purpose | Connect an application through versioned contracts, with the user's delegated authority |
| Functional behavior | The application sends a signed request for its user. The platform reads through approved endpoints. Results return to the application's interface |
| Actors | Application, integrator, business user |
| Inputs | Delegated identity, page context, message; application API |
| Expected outputs | Answer, presentations, proposed form values |
| Preconditions | Agreed contract, registered application, verified capabilities |
| Processing requirements | Signature and expiry checks, version check, error mapping, correlation identifiers |
| Business rules | No direct database access. No administrator credential used on behalf of users. Effective permission is what the user, application, organization, agent and capability all allow |
| Constraints | The candidate's CASMIQ connection is tested only against a simulated CASMIQ. It reads and pre-fills; it does not write |
| Error conditions | Invalid or expired identity, version mismatch, application unavailable, not permitted |
| Dependencies | CASMIQ-side endpoints and delegated identity |
| Acceptance criteria | See [03, integration readiness](03-ARCHITECTURE-AND-TECHNOLOGY.md#46-integration-readiness). The application remains fully usable when the platform is down |

### CAP-17 Observability, audit and evaluation

| Field | Specification |
|---|---|
| Purpose | Explain what happened, detect problems and measure quality |
| Functional behavior | Records a trace per run, audits tool decisions, provides a read-only operations view, runs versioned evaluation sets |
| Actors | User (own traces), administrator, evaluator |
| Inputs | Runtime events, evaluation cases |
| Expected outputs | Trace, audit events, usage, evaluation report |
| Preconditions | Owner or administrator permission |
| Processing requirements | Arguments are hashed in the audit. Evaluation separates automatic checks from human judgement |
| Business rules | An item needing judgement is never passed automatically |
| Constraints | Traces and audit are in memory. No alerting or central monitoring. Live agent-behavior suites have not been run |
| Error conditions | Trace not found, evaluation budget reached |
| Dependencies | All capabilities |
| Acceptance criteria | An approved change can be traced from request to receipt after a restart (not yet met) |

### CAP-18 Recommendations and predictive models

| Field | Specification |
|---|---|
| Purpose | Suggest what to do next in a form the user can check |
| Functional behavior | Prioritization and follow-up skills state the recommendation, reason, evidence, confidence, expiry and proposed action |
| Actors | Business user |
| Inputs | Authorized records, dates, reviewed guidance |
| Expected outputs | Ranked, evidenced recommendations |
| Preconditions | Current records available |
| Processing requirements | Generated by a language model under skill instructions; the recommendation format is a validated schema |
| Business rules | A proposed action is never described as done. Official scores and metrics belong to the application |
| Constraints | The runtime does not enforce the format on every answer. No predictive model, training data or feedback loop exists |
| Error conditions | Missing or stale data must be stated |
| Dependencies | CAP-07, CAP-09. Prediction would need consented history and bias assessment |
| Acceptance criteria | Reviewers agree that priorities follow from the evidence in an agreed share of cases (target not set) |

### CAP-19 Multi-agent delegation

| Field | Specification |
|---|---|
| Purpose | Let a coordinating agent give a narrow task to a specialist |
| Functional behavior | *Planned.* A main agent delegates reading, extraction or simulation to a restricted agent and checks the result |
| Actors | Coordinating agent, delegate |
| Inputs | Task, minimum context, budget |
| Expected outputs | Structured result with evidence |
| Preconditions | Delegate profile approved; executor available |
| Processing requirements | Shared cost and time budget; bounded depth |
| Business rules | A delegate's permissions are a strict subset of its caller's. Delegates cannot approve changes |
| Constraints | Three draft delegate profiles and a plan contract exist. No executor |
| Error conditions | Budget exhausted, delegate failed, conflicting results |
| Dependencies | CAP-14, CAP-17 |
| Acceptance criteria | Shows better quality or cost than one agent on the same evaluation set |

### CAP-20 Shared intelligence foundation

| Field | Specification |
|---|---|
| Purpose | Serve several applications with common knowledge, retrieval, memory and entitlements |
| Functional behavior | *Planned.* Applications own and publish knowledge in a standard form. The platform retrieves across permitted sources and coordinates models and workflows |
| Actors | Application owners, administrators, agents |
| Inputs | Published knowledge packages, organization entitlements |
| Expected outputs | Consistent, permission-aware answers across applications |
| Preconditions | Owner decisions on the foundation; memory separated by application |
| Processing requirements | Proposed: relational database with row-level isolation, hybrid retrieval when measured as better, background jobs, object storage |
| Business rules | Decentralized ownership; central coordination |
| Constraints | Proposal only. Technology choices are not final |
| Error conditions | Stale publication, conflicting sources, missing entitlement |
| Dependencies | CAP-07, CAP-08, CAP-16 |
| Acceptance criteria | A second application connects without core changes and without cross-application data exposure |

## 4. Non-functional requirements

Targets are proposed unless marked as enforced today.

| Quality | Requirement | Today |
|---|---|---|
| **Performance** | Progress visible within 1 second; median answer time agreed before the pilot | No benchmark. Hard limit of 120 seconds per run is enforced |
| **Reliability** | A failed provider, tool or source gives a clear partial or failed result, never false success | Failure states implemented and tested |
| **Scalability** | Several instances share state safely | Not met: traces, approvals and audit belong to one process |
| **Security** | Deny by default; server-side identity; isolation by organization; no secrets in prompts or logs | Runtime controls implemented. Production identity and database-level isolation open |
| **Maintainability** | Reviewed, versioned configuration; small modules; automated tests | Met in the current code base |
| **Extensibility** | A new agent, skill, source or connector needs no change to the turn loop | Met for file-based additions; a second application is unproven |
| **Compatibility** | Versioned contracts; refusal of incompatible versions | Contract in the candidate; Python 3.11 or later |
| **Accessibility** | Web Content Accessibility Guidelines (WCAG) 2.2 level AA for user interfaces | Labels and live regions are present in the preview page; no full audit |
| **Resource efficiency** | Bounded tokens, steps and cost; no model call where rules suffice | Enforced |
| **Privacy** | Minimum necessary context; deletion; known provider terms | Partly met; retention and data-protection decisions are open |

## 5. Interaction design

### 5.1 Interaction model

The basic pattern is **ask, see evidence, decide**. The user asks in ordinary language, the agent answers and shows what it used, and the user decides on any change.

| Mode | Example | Result |
|---|---|---|
| Explain | "How do I schedule a viewing?" | Steps from reviewed application knowledge |
| Find | "Which follow-ups are overdue?" | Records from a tool, with evidence |
| Advise | "What should I do first today?" | Prioritized list with reasons |
| Prepare | "Draft a reply to this message" | Text for the user to edit and send |
| Propose | "Create a call for Friday" | Pending approval with exact values |
| Teach | "This is how we handle a site visit" | Procedure draft to confirm |

### 5.2 User journey

```mermaid
journey
    title Proposed journey of a sales agent with JANE in CASMIQ
    section Start of day
      Open workspace: 3: Agent
      Ask what needs attention: 4: Agent, JANE
      Review reasons and evidence: 4: Agent
    section Before a viewing
      Ask for preparation notes: 5: Agent, JANE
      Correct a missing fact: 3: Agent
    section After a viewing
      Describe what happened: 4: Agent, JANE
      Approve one follow-up: 5: Agent
```

*Proposed. The scores express design intent and are not user-research results.*

### 5.3 Expected agent behavior

- Answers the question first, then gives the supporting detail.
- Separates facts from records, reviewed guidance, and its own suggestion.
- Asks one clear question when a name, date or intention is ambiguous.
- Says when information is missing, old or not permitted. It does not reveal that a forbidden record exists.
- Uses the user's language where it can do so reliably.
- Never says "done" before the application has confirmed it.

### 5.4 Configuration

Agent designers define identity, skills, tool categories, knowledge, limits and evaluation in reviewed files. Organizations would later choose style, enabled skills and budgets within approved limits. Users control their memory, attachments and, where permitted, their model.

### 5.5 Feedback and errors

| Situation | What the user should see |
|---|---|
| Working | Current step in plain words |
| No matching data | What was searched, and how to narrow or change the request |
| Not permitted | A neutral refusal without details about the record |
| Source unavailable | A partial answer and the missing part |
| Limit reached | Which limit, and when to try again |
| Application refused | The application's reason, and that nothing changed |
| Outcome unknown | That the change may or may not have happened, and to check before repeating |

### 5.6 Approval

An approval screen must show the action, the record, each value, the consequence and the expiry. Approve and reject must have equal clarity. Editing a value creates a new proposal. Several changes need separate decisions unless an approved batch design exists. This screen is **not built** in the preview page.

### 5.7 Integration interaction

In CASMIQ the proposed form is an assistant panel that knows the current page. It opens records and pre-fills forms by asking CASMIQ to do so. CASMIQ's own forms, validation and buttons remain the place where the user completes important work.

## 6. Use cases

Status describes what can be shown today. No use case has been validated with customers.

### UC-01 Learn how to do something in the application

| | |
|---|---|
| Problem | Training and manuals are separate from the work |
| Actors | Business user, companion agent |
| Inputs | Question, current page |
| Expected behavior | Retrieve reviewed application knowledge and give steps for the current version |
| Outputs | Steps with sources |
| Benefits | Less waiting for help |
| Limitations | Only covers reviewed topics; the application may change after the knowledge was verified |
| Status | Prototype with application packs |

### UC-02 Prioritize the day (JANE and CASMIQ)

| | |
|---|---|
| Problem | Important follow-ups are spread over several lists |
| Actors | Sales agent, JANE, CASMIQ |
| Inputs | Assigned leads, overdue follow-ups, viewings |
| Expected behavior | Read permitted records, rank actions, explain each |
| Outputs | Short list with evidence and proposed next steps |
| Benefits | Faster start and fewer missed commitments |
| Limitations | Synthetic data today. Ranking quality needs review by experienced sales people |
| Status | Prototype |

### UC-03 Prepare a follow-up and get approval

| | |
|---|---|
| Problem | Promises made in conversations are not recorded |
| Actors | Sales agent, JANE, CASMIQ |
| Inputs | "Create a call for this lead on Friday about financing" |
| Expected behavior | Resolve lead and date, propose the exact activity, wait for approval, execute, report the receipt |
| Outputs | Follow-up record or a clear refusal |
| Benefits | Less typing, no silent change |
| Limitations | Works through the API with synthetic data. The planned first CASMIQ version pre-fills a form instead |
| Status | Prototype |

### UC-04 Prepare for a meeting or viewing

| | |
|---|---|
| Problem | Preparation is rushed and history is incomplete |
| Actors | Sales agent, JANE |
| Inputs | Customer, record history, property facts |
| Expected behavior | Summarize standing, needs, commitments, risks and unknowns |
| Outputs | One-page brief |
| Benefits | Better conversations with customers |
| Limitations | Property and contact tools are not on `main`; more are on the candidate |
| Status | Prototype |

### UC-05 Understand a document

| | |
|---|---|
| Problem | Facts are locked in PDFs, spreadsheets and photos |
| Actors | Business user |
| Inputs | Attached file and question |
| Expected behavior | Check, read and answer with locations in the file |
| Outputs | Answer, extracted facts or table |
| Benefits | Less manual copying |
| Limitations | Scanned pages need OCR, which is not in the preview |
| Status | Implemented for supported formats |

### UC-06 Teach a repeated process

| | |
|---|---|
| Problem | Process knowledge stays with individuals |
| Actors | Process owner, reviewer |
| Inputs | Spoken-style description |
| Expected behavior | Extract, confirm, map, validate, simulate |
| Outputs | Reviewed workflow draft |
| Benefits | Makes a process explicit |
| Limitations | Cannot run the workflow |
| Status | Prototype |

### UC-07 Explain a report (Report Studio)

| | |
|---|---|
| Problem | A chart shows a change but not what to examine |
| Actors | Manager, reporting product, agent |
| Inputs | Official metrics and definitions from the reporting product |
| Expected behavior | Explain, compare and suggest questions without recalculating official figures |
| Outputs | Narrative linked to the metrics |
| Benefits | Easier use of reports |
| Limitations | Needs a contract; none exists |
| Status | Conceptual |

### UC-08 Service desk beyond real estate

| | |
|---|---|
| Problem | Staff search many policies and past cases |
| Actors | Service agent, supervisor, a different application |
| Inputs | Case, policy knowledge |
| Expected behavior | Suggest an answer with sources and prepare the next action |
| Outputs | Draft reply, proposed case update |
| Benefits | Consistent service; shows reuse of the platform |
| Limitations | No application, connector or validation exists |
| Status | Conceptual |

### UC-09 Field sales and distribution

| | |
|---|---|
| Problem | Representatives prepare visits from scattered orders, stock and notes |
| Actors | Field representative, distribution application |
| Inputs | Customer, order history, stock |
| Expected behavior | Prepare a visit brief and propose an order for approval |
| Outputs | Brief, draft order |
| Benefits | Better visits for small distributors |
| Limitations | Requires a second application and separate product knowledge |
| Status | Conceptual |

### Acceptance scenarios common to all use cases

Normal completion, ambiguous input, missing data, unauthorized action, cancellation, retry, provider failure, application unavailable and audit review. Record actor, precondition, input, expected result and observed result for each. A conceptual scenario is not evidence.

## 7. Open questions

1. Should approval live in the assistant panel, in CASMIQ's forms, or in both depending on risk?
2. Which settings may an organization change without a new agent release?
3. Which record types follow leads as verified references?
4. What quality threshold and languages are required for a pilot?
5. How long may conversations, traces and memory be kept?
6. Personas, terms and frequency of use still need confirmation through user interviews.
