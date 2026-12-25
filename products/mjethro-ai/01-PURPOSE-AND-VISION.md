# 01. Purpose and vision

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Development preview; status per capability is in [06](06-READINESS-AND-VALIDATION.md) |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9` |
| Related | [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md), [07 Roadmap](07-ROADMAP.md) |

**Contents:** [1 Identity](#1-product-identity) · [2 Problems](#2-problems-and-opportunities) · [3 Innovation](#3-innovation-strategy) · [4 Applications and users](#4-target-applications-and-users) · [5 Value](#5-business-and-community-value) · [6 Vision](#6-long-term-vision) · [7 Open questions](#7-open-questions)

## 1. Product identity

### 1.1 Definition

MJETHRO-AI is a platform that adds AI agents to business applications without moving the application's data, rules or permissions into the AI. An application connects to it through defined contracts. The platform then provides what every serious AI feature needs and few applications want to build alone:

- a conversation runtime that works with more than one model provider;
- governed knowledge, with ownership, versions, review and access rules;
- a tool layer through which an agent can read records and propose changes;
- human approval for changes;
- limits on cost, time and the number of steps;
- traces that show what was used to produce an answer.

The name stands for **Multi-agent Junction for Expert Task Handling, Reasoning and Orchestration**. It also recalls Jethro in the book of Exodus, who advised Moses to delegate work to capable people instead of handling every case himself. That is the idea of the product: several specialists with clear responsibilities, coordinated by one system. The product was called MIA (Memory & Intelligence Assistant) until December 2026, and some internal identifiers still carry that name.

### 1.2 Positioning

MJETHRO-AI sits between three things that already exist: models, applications and users.

| It is | It is not |
|---|---|
| A reusable intelligence layer for applications | A language model. It uses models from external providers |
| The place where agents, knowledge and tools are configured and controlled | A CRM or a second copy of a CRM. The application stays the source of business truth |
| A host for several agents with different identities | One chatbot. JANE is one agent, and more can exist |
| A controlled path from a request to an approved action | An autonomous system that changes records by itself |

### 1.3 Relationship to JANE and CASMIQ

```mermaid
flowchart TB
    subgraph APP["Business application"]
        CASMIQ["CASMIQ<br/>data, rules, permissions, screens"]
    end
    subgraph AGENT["User-facing agent"]
        JANE["JANE<br/>real estate sales expertise and personality"]
    end
    subgraph PLATFORM["Reusable platform"]
        MJ["MJETHRO-AI<br/>runtime, knowledge, tools, controls"]
    end
    USER(["Sales agent"]) --> CASMIQ
    CASMIQ -. "proposed: embeds" .-> JANE
    JANE -. "proposed: powered by" .-> MJ
    MJ -. "in development: approved contracts" .-> CASMIQ
    OTHER["Future agents and applications"] -. "future" .-> MJ
```

CASMIQ decides what a lead is, who may see it and which changes are valid. MJETHRO-AI interprets the request, finds knowledge, selects tools and coordinates the work. JANE contributes the specialist: how to prepare for a viewing, how to explain a reservation, how to speak with a busy sales agent. The integration is designed and partly built; it is not live. See [03, integration](03-ARCHITECTURE-AND-TECHNOLOGY.md#4-integration-architecture).

### 1.4 Philosophy

1. **The application is right about its own business.** The AI may explain a record. It does not redefine it.
2. **Permission is checked where it can be enforced.** Instructions to a model guide behavior. They are never the thing that protects data.
3. **A change needs a person.** The agent proposes; a person approves the exact change.
4. **Say what is known, and from where.** Answers refer to sources and tool results. Uncertain outcomes are reported as uncertain.
5. **Use the smallest thing that works.** Simple deterministic mechanisms come first. Heavier technology is added when measurement shows the need.
6. **The application must keep working when the AI does not.**

### 1.5 Objectives

| Objective | How we will know |
|---|---|
| Give applications useful, context-aware agents | Task success in evaluated scenarios ([06, metrics](06-READINESS-AND-VALIDATION.md#7-success-metrics)) |
| Keep business data and authority in the application | No direct database access; every action goes through an authorized contract |
| Make agent behavior controllable and reviewable | Versioned agents, skills, knowledge and releases; a trace for each run |
| Reuse the platform across agents and applications | A second application connects without changes to the core runtime |
| Keep operating cost predictable | Enforced budgets per request, per user and per day |

### 1.6 Scope

**In scope:** agent runtime, agent configuration, skills, knowledge, memory, model access, tool control, approvals, file reading, document generation, workflow coordination, integration contracts, evaluation and tracing.

**Out of scope:** business record storage, application permission rules, official business metrics, application screens, and training of foundation models.

## 2. Problems and opportunities

### 2.1 Limits of conventional applications

Business applications store information well and explain it poorly. A sales agent who wants to know what to do first today opens several lists, compares dates and remembers what was promised. The data is present, but the user does the joining, the interpretation and the prioritization. Each new report or filter answers one fixed question.

### 2.2 Limits of standalone AI conversations

A general chat assistant can reason and write. Used beside a business application it has five recurring limits:

| Limit | Consequence | MJETHRO-AI's response |
|---|---|---|
| It does not know the application | Generic or wrong instructions | Reviewed application knowledge ([CAP-07](02-DESIGN-AND-SPECIFICATIONS.md#cap-07-governed-knowledge-and-retrieval)) |
| It cannot see current records | The user copies data by hand | Authorized read tools ([CAP-09](02-DESIGN-AND-SPECIFICATIONS.md#cap-09-tool-registration-and-controlled-execution)) |
| It does not know what the user may see | Data can leak or be mixed | Permission checks in the platform and again in the application |
| It may invent an identifier or a result | Work on the wrong record, false confirmations | Identifier grounding and execution receipts ([CAP-10](02-DESIGN-AND-SPECIFICATIONS.md#cap-10-identifier-grounding-and-verified-references)) |
| It leaves no business record of what happened | No review or accountability | Traces and audit events ([CAP-17](02-DESIGN-AND-SPECIFICATIONS.md#cap-17-observability-audit-and-evaluation)) |

### 2.3 Integration challenges

Adding AI to one feature is easy; adding it responsibly to a whole product is not. Each team must solve provider differences, prompt management, access control, cost control, failure handling and evaluation. If every application solves these separately, the solutions diverge and none is tested deeply. If the AI layer is allowed to copy business data to make things simpler, two systems start to disagree about the truth.

### 2.4 Need for contextual intelligence

The same question has a different answer depending on who asks, in which organization, on which screen, about which record and on what date. "Can I move this viewing?" depends on the viewing, the user's role, the application's rules and the current state. A useful agent therefore needs *assembled* context: identity, page, live records, reviewed knowledge, recent conversation, and approved personal preferences, each with a known level of trust.

### 2.5 Business-process opportunities

Much sales and administrative work follows a pattern: notice something, look up the facts, prepare a message or record, ask someone, complete it, follow up. Agents can shorten the preparation steps now, with a person approving the result. Longer sequences need reliable workflow execution, which is planned ([CAP-14](02-DESIGN-AND-SPECIFICATIONS.md#cap-14-teachable-procedures-and-workflow-drafts)).

### 2.6 Decision-support opportunities

A recommendation is useful when the user can check it. MJETHRO-AI's recommendation format separates the claim, the reason, the evidence, the confidence and the proposed action. This makes prioritization, lead assessment and meeting preparation reviewable instead of oracular.

## 3. Innovation strategy

The platform builds on established parts: external language models, the Model Context Protocol (MCP), standard web technology and a standard full-text index. What CrisHub contributes is the control and coordination between them. The claims below describe engineering design. No patent, benchmark or novelty search supports a claim of being first or unique.

### 3.1 Primary innovations

#### A. Permission as an intersection, checked at every step

**Purpose.** An agent must never gain access because a prompt was written loosely or a tool was connected.

**Mechanism.** A tool is offered only when all of these agree: the agent's profile permits its category, the selected skill needs that category, the user's role has the capability, the tool is declared in the platform's manifest, and the capability registry has enabled it for this agent and this environment. The same checks run again when the tool is called. The application then applies its own rules. One missing condition is enough to stop the call.

**Design and architecture:** [CAP-09](02-DESIGN-AND-SPECIFICATIONS.md#cap-09-tool-registration-and-controlled-execution), [03, section 5](03-ARCHITECTURE-AND-TECHNOLOGY.md#5-security-and-reliability). **Flow:** [04, 3.6](04-PROCESS-AND-DESIGN-FLOWS.md#36-tool-authorization-and-validation). **Status:** Implemented. **Next:** the user's identity and permission delegated by the application itself.

#### B. Identifier grounding

**Purpose.** A language model can produce a plausible record number that belongs to someone else's customer. Validating the number's format does not catch this.

**Mechanism.** Each tool declares which arguments name a record. Before a call, the platform checks where the identifier came from. It must appear in a tool result of the same run, in a recent verified reference of the same conversation, in the user's current message, or in the page the user is viewing. Otherwise the call is blocked before the application receives it. A tool that neither declares nor disclaims such arguments cannot be registered. Grounding answers "where did this identifier come from?". It does not replace authorization, which answers "may this user use it?".

**Design:** [CAP-10](02-DESIGN-AND-SPECIFICATIONS.md#cap-10-identifier-grounding-and-verified-references). **Flow:** [04, 3.6](04-PROCESS-AND-DESIGN-FLOWS.md#36-tool-authorization-and-validation). **Status:** Implemented. **Next:** more record types, and re-verification through the application.

#### C. Approval bound to the exact change

**Purpose.** "The user said yes" is weak if the action can change between the question and the execution.

**Mechanism.** When an agent proposes a change, the platform stores a pending approval with a digest calculated from the organization, the user, the tool, the exact arguments and a random value. Only the same user can approve it, once, within ten minutes, by returning that digest. Before execution the platform repeats discovery, authorization, validation and grounding. If the application refuses, the result is "refused", not "done". If the answer to a change is lost, the result is "outcome unknown" and the platform does not repeat it automatically.

**Design:** [CAP-11](02-DESIGN-AND-SPECIFICATIONS.md#cap-11-human-approval). **Flow:** [04, 3.7](04-PROCESS-AND-DESIGN-FLOWS.md#37-approval-and-execution-of-a-change). **Status:** Prototype. **Next:** durable approvals and an approval screen.

#### D. Governed knowledge with explicit evidence

**Purpose.** Retrieval is only as good as the governance of what is retrieved.

**Mechanism.** Every knowledge source has an owner, scope, version, validity period, evidence status and access policy. Published versions do not change; a correction creates a new version. Access and validity are applied *before* ranking, so a source the user may not see cannot influence results. Material extracted by AI starts as a draft, must quote its source word for word, and needs a different person to publish it. Knowledge derived from several sources inherits the strictest restrictions.

**Design:** [CAP-07](02-DESIGN-AND-SPECIFICATIONS.md#cap-07-governed-knowledge-and-retrieval). **Flow:** [04, 5.1](04-PROCESS-AND-DESIGN-FLOWS.md#51-knowledge-lifecycle). **Status:** Implemented with lexical retrieval. **Next:** application-owned publication and measured hybrid retrieval.

#### E. Application knowledge as a package, separate from authority

**Purpose.** An agent must understand an application without that understanding becoming a permission.

**Mechanism.** An Application Intelligence Pack describes an application's concepts, screens, workflows and terms as reviewable data tied to an application version. It never grants a tool. Two separate artifacts describe actions: the application's own catalog of what it offers, and the platform's registry of what has been verified and enabled. Knowing that an action exists and being allowed to use it are different facts.

**Design:** [CAP-16](02-DESIGN-AND-SPECIFICATIONS.md#cap-16-application-integration). **Status:** Implemented for packs and registry; live integration in development.

#### F. Teachable procedures that cannot smuggle in authority

**Purpose.** The people who know a process best are rarely the people who can program it.

**Mechanism.** A user describes a procedure in ordinary language. The platform extracts the steps with a quotation for each, maps them to known micro-actions, reports what it cannot map, validates the draft and simulates it without calling the application. The user can correct it, which creates a new version. A step for which the user or agent has no permission stays blocked.

**Design:** [CAP-14](02-DESIGN-AND-SPECIFICATIONS.md#cap-14-teachable-procedures-and-workflow-drafts). **Status:** Prototype; execution of taught workflows is not built.

#### G. Release control for agents

**Purpose.** An agent's behavior depends on its prompt, skills, model and limits. Changing one of them silently changes the product.

**Mechanism.** A release record lists each agent's components with digests, the environments it may run in, the models allowed and its budget ceilings. The runtime checks this at start-up. A changed component or a missing approval prevents a start in a controlled environment.

**Design:** [CAP-02](02-DESIGN-AND-SPECIFICATIONS.md#cap-02-agent-configuration-and-release-control). **Status:** Implemented. No agent has an approval yet.

### 3.2 Original engineering contributions

CrisHub developed the runtime and its bounded turn loop, the skill format and selection, the tool gateway, the capability registry, identifier grounding, the approval mechanism, the knowledge lifecycle and access model, the pack format, the cost reservation and settlement logic, the file security gate and routing, the micro-action catalog, the workflow draft validator and simulator, the release controls and the evaluation harness. External components are listed in [03, technology](03-ARCHITECTURE-AND-TECHNOLOGY.md#33-crishub-developed-and-external-components).

### 3.3 Differentiation

| Compared with | Usual strength | Where MJETHRO-AI differs | Where the other choice is better |
|---|---|---|---|
| A general AI chat product | Broad ability, polished interface | Knows the application, the user's permissions and the approval rules | Open-ended personal tasks unrelated to an application |
| An AI feature built into one application | Tight fit | Reusable across agents and applications, with shared controls | One small feature with no need for reuse |
| A general agent framework | Speed of building, many connectors | Opinionated controls for identity, grounding, approval and cost | Research, or prototypes that need many integrations quickly |
| Conventional workflow automation | Predictable execution at scale | Interprets language and prepares unstructured work | Fixed high-volume processes. Execution engines are complementary |

### 3.4 Alternatives considered and reasons

| Choice | Alternatives | Reason |
|---|---|---|
| Own bounded runtime | A third-party agent framework | The control points (authorization, grounding, approval, budget) are the product. Owning the loop keeps them visible and testable |
| Modular single service | Microservices from the start | One team and an evolving domain. Boundaries exist in code and can be separated later |
| Lexical retrieval first | Vector search from the start | Fewer parts, explainable ranking, no embedding cost. Known weakness: different wording and mixed languages |
| Rule-based skill selection first | Model-based routing | Predictable and free. Model routing must first show better results in evaluation |
| Application contracts | Direct database access | The application's rules and permissions remain in force |
| Multiple model providers | One provider | Different cost, quality and policy needs. No automatic switching, so data never goes to an unexpected provider |

The decisions with trade-offs and consequences are in [03, section 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-architecture-decisions).

### 3.5 Opportunities for further innovation

These are research directions, not commitments: federated knowledge where each application publishes its own reviewed knowledge; retrieval that combines words and meaning and is measured in English, Filipino and mixed Taglish; delegation between specialist agents with strictly smaller permissions; learning useful procedures from approved corrections; and evaluation methods for business safety as well as fluency. See [07](07-ROADMAP.md).

## 4. Target applications and users

### 4.1 Users

| User | Need | What the platform offers | Today |
|---|---|---|---|
| **Business user** (first: a sales agent) | Faster orientation, preparation and follow-up | Questions about the application and records; drafts; proposed actions | Preview with synthetic data |
| **Manager** | Clear view of work and risk | Explanations and summaries within the manager's permissions | Role exists in the preview; evaluation still small |
| **Application integrator or developer** | Add an agent without building an AI platform | Contracts, connector interface, registry, packs | Internal use only |
| **Knowledge owner** | Keep answers correct | Draft, review, publish, supersede and revoke | Implemented; administration is by API and command line, with a read-only overview page |
| **Agent designer** | Define an agent's expertise and limits | Agent profiles, skills, evaluation sets | Implemented as reviewed files; no visual editor |
| **Administrator or security reviewer** | Control access, cost and releases | Registry, release records, budgets, traces | Partly durable; see [06](06-READINESS-AND-VALIDATION.md) |

### 4.2 Organizations and industries

**Initial:** real estate sales organizations, through JANE and CASMIQ. The domain is a good first test. It combines many customer conversations, time-critical follow-up, property knowledge, documents and decisions that need approval.

**Potential later:** service businesses, distribution and field sales, property management, education administration and professional services share similar patterns of records, knowledge, follow-up and approval. No agreement or validation exists in these industries. They are possibilities, not markets already served.

## 5. Business and community value

These are the benefits the product is designed to deliver. None has been measured with customers yet; [06](06-READINESS-AND-VALIDATION.md#7-success-metrics) defines how they should be measured.

| Value | How it could arise | Condition |
|---|---|---|
| **Accessibility** | People ask in their own words instead of learning every screen | Quality in Filipino and Taglish must be measured. Accessible interfaces are needed |
| **Productivity** | Less searching, joining and rewriting | Answers must be correct enough that checking is quicker than doing |
| **Operational efficiency** | Fewer missed follow-ups, better preparation | Requires live, authorized application data |
| **MSME enablement** | Small firms gain abilities that otherwise need specialist staff | Predictable, affordable cost. The per-user limits exist for this reason |
| **Economic opportunity** | A platform on which local specialists can package expertise as agents and knowledge | Requires a stable authoring process and a commercial model, neither defined yet |
| **Customer benefit** | Faster, better-informed replies from the people customers deal with | The human stays responsible for what is sent |
| **Community benefit** | Applied AI engineering experience and Philippine business language in evaluated systems | Depends on adoption and on sharing suitable results |

There are costs too. Using agents adds model expense, a dependency on external providers, review work for knowledge owners and the risk of over-trusting fluent text. The design reduces these but does not remove them.

## 6. Long-term vision

The long-term aim is a common intelligence layer for CrisHub products and, later, for others: many specialized agents, each with its own identity and expertise, sharing one controlled foundation.

| Direction | Standing |
|---|---|
| Reusable platform, separate from any one application | **Established.** It governs the current architecture |
| Applications own data and authority; the platform owns intelligence and orchestration | **Established** (integration architecture adopted 2026-12-25) |
| JANE as the first specialist agent and CASMIQ as the first application | **Established direction**; integration in development |
| Several agents and identities on one runtime | **Partly built.** Several profiles exist, one runs |
| Shared foundation for knowledge publication, retrieval, memory and entitlements across applications | **Proposed.** Owner decisions are open |
| Specialist agents that cooperate on one task | **Planned** in limited form; broader autonomy is research |
| Agents for other products such as Workflow Studio and Report Studio | **Proposed** |
| Offering the platform to third-party applications | **Possible.** No packaging, pricing or support model is defined |
| Predictive models trained on business outcomes | **Conceptual.** Needs consented, sufficient data |
| Research on multilingual business agents and safe delegation | **Aspiration** |

## 7. Open questions

1. Who owns product decisions for the shared foundation, and which applications follow CASMIQ?
2. What commercial model fits: part of CASMIQ, a separate service, or both?
3. Which user outcome will be the first to be measured with real users?
4. When does JANE's own profile become ready for review, and by whom?
5. Which languages must meet a quality threshold before a pilot?
