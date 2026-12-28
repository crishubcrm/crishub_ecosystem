# CASMIQ — Product & Innovation Portfolio
*Expanded public working master | Working narrative, not a verified technical specification | As of: December 25, 2026 | Not a final or approved submission*

**AI that keeps buyers from being forgotten.**

**Intelligent business operations, starting with real estate.**

## Contents
1. Executive summary and verified current stage
2. Executive overview and company introduction
3. CASMIQ vision and ecosystem
   - Capability maturity matrix
   - Prototype evidence and demo reference
   - Target market and competitive landscape
4. MJETHRO-AI and JANE (separate and preview initiatives)
5. Workflow Studio (separate platform, development preview)
6. Report Studio (planned initiative)
7. Integrated innovation and intelligent matching (proposed)
8. Product and technical readiness
9. Community impact and future opportunities
10. Validation, responsible technology and roadmap

## 1. Executive summary and verified current stage
CASMIQ is CrisHub Solutions Inc.'s flagship **real estate sales CRM SaaS** for Philippine real estate teams. It is built around one idea: **no buyer should be forgotten** during a long, high-value purchase.

**The innovation.** A buyer rarely says no outright. More often a reply comes late, a site visit (tripping) is never confirmed, or an approval waits, and nobody can say when the purchase was lost. CASMIQ follows the buyer journey from first inquiry to reservation. Its working staging foundation gives each lead a source, an owner and an arrival time; tracks first response and follow-up; shows rule-based reasons why a lead needs attention; and keeps site visits, approvals and documents with the record. The intended next layer, **in development**, adds AI that reads inquiries in English, Filipino and Taglish, detects when a purchase is stalling, explains why with visible rules, and prepares the next step for a person to approve. Nothing is sent or booked without human approval.

**Verified current stage (as of December 25, 2026).**

| Item | Status |
|---|---|
| Product | CASMIQ, real estate sales CRM SaaS |
| Stage | Functional prototype / MVP in staging |
| Demonstration | [staging.casmiq.uk](https://staging.casmiq.uk), using sample data; planned production address app.casmiq.uk |
| Commercial status | Pre-revenue; no paying customers claimed |
| AI adviser (reading, drafting, approval window) | In development; not shown as a released capability |
| Next commercial step | Structured 60-day pilots with Philippine real estate sales teams (planned) |

**Separate and future initiatives.** MJETHRO-AI is an independent AI software platform in development preview. JANE is a real estate AI assistant in preview branches only. Workflow Studio is a separate workflow automation platform in development preview; it is not in production and not connected to CASMIQ. Report Studio is a planned / development initiative. They are described later in this portfolio as separate technologies and architectural vision, not as deployed CASMIQ capabilities.

## 2. Executive overview and company introduction
Business applications typically provide predefined interfaces, processes and reports. Users must navigate features, interpret information, coordinate activities and decide what to do next. CrisHub aims to progressively integrate intelligence into these activities through CASMIQ, its flagship intelligent business operations platform.

Real estate is the first commercial application. Existing operational capabilities provide a practical environment in which new technology can be integrated and validated. The broader vision is reusable technology that can serve multiple industries: MJETHRO-AI for intelligence, Workflow Studio for adaptable processes, and Report Studio for accessible analytics. None of these separate or planned initiatives is a deployed CASMIQ production product.

CrisHub brings together engineering, software development, automation, digital marketing and domain experience. See the [company portfolio](../company-portfolio/MASTER-PORTFOLIO.md) for the separate organizational narrative.

## 3. CASMIQ — Business operations, reimagined through intelligence
### Opportunity
Fragmented information, repetitive administrative work, rigid processes and fixed reporting can limit the usefulness of business software. Adding a chatbot alone does not resolve business context, permissions, accuracy or operational accountability. CASMIQ aims to connect intelligence, automation and analytics to the application environment.

### Buyer-journey innovation
CASMIQ is designed as one loop across the purchase: **notice** when a buyer needs attention, **explain** why with visible rule-based reasons, **prepare** the next step, and let a person **approve**, edit or dismiss it. Learning from recorded decisions is planned. Today, the staging demonstration shows the operational base and rule-based attention reasons. The AI reading, drafting and approval steps are in development.

| Step in the purchase | What can go wrong | CASMIQ response | Status |
|---|---|---|---|
| First message | No one is assigned; the reply comes late | Inquiry captured with source, owner and arrival time; first-response clock and attention reasons | Live on Staging Demo |
| Follow-up | The buyer goes quiet and no one notices | Lead record shows last contact, next task and overdue steps | Live on Staging Demo |
| Site visit | The request stays in a group chat | Trippings with transport requests | Live on Staging Demo |
| Offer or approval | The approver does not know someone is waiting | Requests and named approvers | Live on Staging Demo |
| Understanding and drafting | Inquiries in Taglish need careful replies | AI reads needs, drafts replies and visit requests for approval | In development |

Illustrative problem framing based on real estate sales work identified by the founders; pilots will measure how often each issue occurs.

### Existing foundation
Previously documented capabilities include Facebook Lead Ads capture, lead pools, customer records, first-response monitoring, agent coordination, property viewings (trippings), operational requests and approvals, dashboards, forecasting, calendar synchronization, branding, role controls, two-factor authentication and audit features. Revalidate these against the current application before describing them as current release capabilities.

### Executive logical architecture
The following is a proposed conceptual architecture for the wider ecosystem, not a verified deployment diagram. JANE, MJETHRO-AI, Workflow Studio and Report Studio are shown as proposed future connections; none is deployed in CASMIQ today.

```mermaid
flowchart TD
 U[Business users] --> C[CASMIQ application]
 C -.-> J[JANE agent - preview only, proposed]
 C --> W[Operational workspace]
 C --> R[Business insights]
 J -.-> M[MJETHRO-AI - development preview, separate platform]
 W -.-> F[Workflow Studio - development preview, separate platform]
 R -.-> S[Report Studio - planned]
 M --> B[Shared business services]
 F --> B
 S --> B
 B --> D[Authorized data, APIs, rules and audit]
 M --> A[External AI model services]
```

### Executive input–process–output
| Inputs | Processing | Outputs |
|---|---|---|
| User requests, customer records, business events, policies | Contextual AI interpretation, configurable process execution, governed reporting | Responses, proposed actions, recommendations, reports and operational insights |

Intended value: more accessible, adaptable and efficient business operations. Outcomes require measurement.

### Capability maturity matrix
Labels follow the December 2026 working Startup Portfolio: *Live on the demo*, *Built, next release*, *In development* and *Planned*. Items marked for revalidation should be checked against the current staging build before export.

| Capability | Owner | Maturity |
|---|---|---|
| Agent, manager and admin workspaces | CASMIQ | Live on Staging Demo |
| Facebook Lead Ads capture, lead pool and ownership | CASMIQ | Live on Staging Demo (revalidate) |
| First-response clock and rule-based attention reasons | CASMIQ | Live on Staging Demo |
| Trippings, transport requests, approvals and documents | CASMIQ | Live on Staging Demo (revalidate) |
| Dashboards, sales forecast and calendar synchronization | CASMIQ | Live on Staging Demo (revalidate) |
| Organization-level data separation; role controls, two-step sign-in and audit trail | CASMIQ | Live on Staging Demo (revalidate) |
| Automation rules and deal stage editor | CASMIQ | Built / Next Release |
| My Reports and Reports Assistant | CASMIQ | Built / Next Release |
| Guided company setup | CASMIQ | Built / Next Release |
| AI reading of English, Filipino and Taglish inquiries | CASMIQ AI adviser | In development |
| Draft replies and visit requests; approval window and decision record | CASMIQ AI adviser | In development |
| Orchestrator coordinating AI steps | CASMIQ AI adviser | In development |
| Photo, screenshot and document intake | CASMIQ | Planned |
| Free buyer safety page | CASMIQ | Planned |
| Learning from pilot results | CASMIQ | Planned |
| MJETHRO-AI (MJETHRO Intelligence) | Separate platform | Development Preview (separate platform); not live in CASMIQ |
| JANE | Separate assistant | Preview Only (preview branches); not deployed in CASMIQ |
| Workflow Studio | Separate platform | Development Preview (separate platform); not in production, not connected to CASMIQ |
| Report Studio | Planned initiative | Planned / development |
| Intelligent matching | Ownership open | Planned / Proposed |

### Prototype evidence and demo reference
- **Working demonstration:** [staging.casmiq.uk](https://staging.casmiq.uk) (sample data). Planned production address: app.casmiq.uk.
- **[Placeholder — sanitized screenshot: agent home and lead list showing attention reasons]**
- **[Placeholder — sanitized screenshot: lead record with arrival, first response, last contact and next task]**
- **[Placeholder — sanitized screenshot: manager team overview and reporting]**
- **[Placeholder — sanitized screenshot: tripping or approval record]**
- **[Placeholder — walkthrough video link, if approved for public release]**

Screenshots for the final submission export should come from the staging demonstration, use fictional sample data only, be annotated with the visible function, and carry a maturity label. The AI adviser is in development and should not be shown as a released screen; design illustrations must be labeled as such.

### Target market and competitive landscape
**Target market.** Philippine real estate: solo brokers and agents, and brokerages or developer sales teams, initially about 5 to 50 agents. Initial validation focus: Cavite and Metro Manila. CASMIQ is intended for licensed brokers and properly accredited salespersons.

**Alternatives Philippine teams use today.**

| Alternative | What it is typically used or known for | How CASMIQ is designed to differ |
|---|---|---|
| Chat apps and spreadsheets (Messenger, Viber, SMS, spreadsheets) | Free and familiar; inquiries and follow-ups handled manually | Keeps an owner, a response clock and a history for every buyer |
| Generic global CRMs (for example HubSpot, Zoho CRM, Salesforce, Bitrix24) | Broad sales pipelines and reporting; some offer alerts for stalled deals | Built around local practice: Taglish inquiries, trippings, transport and local approvals, with explained attention reasons |
| AI chatbots and assistants | First replies, buyer questions and viewing schedules | Follows later steps after the first reply, explains delays and prepares the next action for approval (AI parts in development) |
| Local real estate lead and brokerage tools, including emerging AI lead tools | Listing discovery, AI-assisted marketing, client records, follow-ups and bookings | Connects buyer needs, visible risk reasons and human approval in one buyer-journey process |

A careful positioning statement from the December 2026 working Startup Portfolio: among the local products reviewed from public vendor pages and press reports in December 2026, none publicly described explaining why a purchase is stalling between first reply and reservation and then preparing the next step for approval. Those products were not tested, and their features may change. This is a positioning hypothesis to validate, not a claim of superiority.

### Technology boundaries
CASMIQ owns industry-facing application experiences. The proposed reusable engines should expose documented integration contracts and avoid unnecessary coupling to real-estate-specific data. Domain adapters can supply entities, rules and context. Shared services should enforce identity, authorization, tenant isolation and audit.

## 7. MJETHRO-AI and JANE — separate and preview initiatives
*Maturity: MJETHRO-AI is an independent platform in development preview. JANE exists in preview branches only. Neither is deployed in CASMIQ.*
### Product identity
MJETHRO-AI (MJETHRO Intelligence) is an independent, reusable AI software platform, currently in development preview. JANE is the AI agent for people who work in the sales CRM. It is not customer-facing, exists in preview branches only and is not commercially deployed. The design intent is that JANE, or other future agents, could use MJETHRO-AI, and that a JANE experience could later be offered inside CASMIQ. These integrations are proposed and are not live. The underlying engine is intended to be transparent to users.

### Opportunity
General-purpose chat interfaces may not know the user's business context or have authorized application tools. Natural-language interaction becomes operationally valuable when grounded in relevant information and connected to validated business actions.

### Proposed architecture (design intent, not a deployed integration)
```mermaid
flowchart TD
 U[User] <--> J[JANE]
 J <--> M[MJETHRO-AI orchestration]
 M <--> L[External AI model]
 M --> C[Context and intent processing]
 C --> T[Tool selection and validation]
 T --> P[Authorization and business rules]
 P --> H{Approval required?}
 H -->|Yes| A[User confirmation]
 H -->|No| E[Authorized backend execution]
 A --> E
 E --> R[Result and audit]
 R --> J
```
Logical responsibilities: agent interface, intent interpretation, context management, model orchestration, tool registry, input validation, execution coordination, response generation and monitoring. Backend services remain authoritative for permissions and business rules.

### IPO
| Input | Process | Output |
|---|---|---|
| Natural-language question | Interpret intent and retrieve authorized context | Grounded answer |
| Business request | Select tool, validate parameters and permissions | Proposed action |
| Confirmed action | Execute through authorized application API | Result and audit record |

### Major innovations
**Natural-language interaction:** support familiar English, Filipino and Taglish where validated. Reduce navigation burden without removing conventional interfaces.

**Context-aware intelligence:** retrieve relevant business records and user context, limit data to authorized scope, and ground responses in available information. Investigate retrieval-augmented generation only where appropriate; do not assume it is implemented.

**Agentic execution:** translate intentions into structured tool requests, validate arguments, enforce backend permissions and seek confirmation for consequential operations. Do not allow model output to bypass application rules.

**Orchestration and model integration:** use external model services where appropriate; CrisHub's proposed engineering contribution is application integration, context, tool coordination and execution controls, not ownership of foundation models. Investigate provider abstraction, latency and inference cost.

**Reliability:** handle ambiguous requests, unavailable records, tool failures and unsupported answers. Prefer clarification or explicit limitations to invented information. Record execution outcomes and monitor failures.

### Demonstration scenario (illustrative)
Agent: “Jane, sino sa mga buyers ko ang kailangan kong balikan today?”
In this illustration, JANE interprets the question, retrieves authorized customer records and pending commitments, presents prioritized follow-ups with reasons and offers to prepare messages for review. Fictional examples must be labeled; demonstrate actual behavior separately. This scenario is not a demonstration of a deployed CASMIQ feature.

### Validation and reuse
Measure intent accuracy, authorized task success, permission enforcement, task time, response quality and cost. Compare against manual navigation. Future agents in customer service or operations could reuse the engine if integration boundaries are established. MJETHRO-AI remains in development preview and JANE in preview branches only.

## 8. Workflow Studio — Business software that adapts to the way you work
*Maturity: development preview; a separate platform, not in production and not connected to CASMIQ.*
### Current state
Status as of December 25, 2026, tested in development with sample data only. There are no customers and no measured business results.

| Works in development | Not working yet |
|---|---|
| Editing a process in the browser, checking it and publishing it as an unchangeable version | Starting work from a business event, a schedule or a form |
| Running a published version reliably, including recovery after an interruption | Enforcing who is assigned, and escalating late work |
| Human tasks and approvals, through the service | Studio screens for runs, tasks, approvals and reports, which show simulated data |
| Three actions: a table report, a file upload to Google Drive (tested with a stand-in, not the live service) and a query of sample customer records | AI-assisted steps, and connections to CASMIQ, MJETHRO-AI, JANE and Report Studio, which are proposed |

The full record is in the [Workflow Studio documentation](../../products/workflow-studio/README.md) and its [readiness and validation](../../products/workflow-studio/06-READINESS-AND-VALIDATION.md).

### Opportunity and approach
Organizations in the same industry may follow different procedures. Fixed software behavior can require developer intervention for process changes. Workflow Studio aims to enable authorized users to configure supported processes within controlled application boundaries.

### Target architecture
This is the intended design. Event and schedule starts and AI-assisted steps are not built yet.

```mermaid
flowchart TD
 D[Visual workflow designer] --> V[Validated versioned definition]
 E[Business event or schedule - planned] -.-> X[Execution engine]
 V --> X
 X --> C{Condition}
 C --> A[Authorized business action]
 C --> H[Human approval]
 C -.-> I[AI-assisted step - planned]
 A --> L[Execution history]
 H --> L
 I -.-> L
```

### IPO
| Inputs | Processing | Outputs |
|---|---|---|
| Events, definitions, rules, decisions | Trigger evaluation, condition processing, scheduling, state and execution | Tasks, notifications, approvals, authorized operations and logs |

### Major innovations and engineering touchpoints
Visual configuration should represent events, conditions, decisions and actions without requiring source-code changes for supported variations. Event-driven execution responds to record changes or schedules. Version definitions, validate configuration and explore simulation before activation. Track execution state, retries, failure handling and duplicate-action prevention. Human approvals preserve judgment and accountability. AI-assisted steps may interpret unstructured information or propose actions, while deterministic rules govern critical decisions. Audit and monitoring should explain what ran, why and with what outcome.

### Demonstration
**Executed in development.** A process with one amount limit and one approver ran through the service with sample data, and open cases stayed on their original version after a new version was published. The steps and observed results are in the [demonstration record](../../products/workflow-studio/06-READINESS-AND-VALIDATION.md#demo-1-conditional-approval).

**Illustrative, not yet possible.** A new inquiry triggers a configured follow-up period. If contacted, complete the workflow; otherwise notify the assigned agent and escalate unresolved work according to organizational policy. Test both branches, failure behavior and execution history. Existing built-in CASMIQ workflows are distinct from Workflow Studio.

### Value and validation
Potential benefits: fewer manual steps, more consistent processes, less developer dependency and clearer accountability. Measure execution reliability, configuration effort, manual steps removed and escalation accuracy. Future applications include service requests, onboarding and administrative approvals.

## 9. Report Studio — From business questions to actionable insights
*Maturity: planned / development initiative; not a deployed CASMIQ module.*
### Opportunity and approach
Fixed reports can limit information exploration. Generative AI can simplify requests but must not invent business numbers. Report Studio aims to combine configurable reporting, authorized data access, validated calculations and AI-assisted interpretation.

### Proposed architecture
```mermaid
flowchart TD
 U[Report designer or natural-language request] --> D[Structured report definition]
 D --> V[Validate metrics, filters and permissions]
 V --> Q[Governed query and calculation engine]
 Q --> R[Tables and charts]
 R --> I[Grounded AI interpretation]
 R --> S[Save reusable report definition]
```

### IPO
| Inputs | Processing | Outputs |
|---|---|---|
| Questions, business records, reporting requirements | Interpret intent, validate definition, query authorized data, calculate and visualize | Reports, charts, summaries and insights |

### Major innovations and engineering touchpoints
Self-service reporting should allow supported configurations without bespoke development. Define business semantics, metrics, filters, dimensions and data sources. Natural-language reporting translates a request into a validated report definition, not unrestricted database access. The reporting engine calculates totals; AI explains results using actual output. Explore chart selection, reusable definitions, sharing permissions, query performance and reproducibility. Handle ambiguity by asking for missing definitions rather than guessing.

### Demonstration (illustrative)
A manager requests monthly inquiries, property viewings and reservations by team. The system interprets the request, validates metrics and access, calculates results and produces charts with grounded observations. Compare totals against trusted source records and save the definition if supported. Do not use fabricated figures as product evidence.

### Value and validation
Potential benefits: reduced report preparation time, improved accessibility and operational visibility. Measure calculation accuracy, report generation time, task completion and reproducibility. Future reuse depends on application-independent reporting definitions and governed data integration. Existing dashboards are not proof that Report Studio is implemented.

## 10. Integrated innovation and intelligent matching
### Connected business journey
In a proposed future scenario, a customer inquiry enters CASMIQ. MJETHRO-AI may interpret requirements; Workflow Studio may coordinate assignment, follow-up and escalation; JANE may assist the agent; Report Studio may summarize inquiry handling and conversion performance. This is a target integrated scenario, not a claim of current end-to-end operation.

### Intelligent matching
A buyer requests a townhouse in Cavite near schools within a monthly budget. Interpret requirements into structured criteria, apply eligibility and hard constraints, rank relevant properties and explain recommendations. Start with deterministic rules and structured matching; explore machine learning only with reliable data, a baseline and measurable improvements. Do not treat generative AI as proof of proprietary machine learning. Matching ownership within the ecosystem remains open.

### Differentiation
CRM, AI assistants, workflow and BI products already exist. The proposed differentiator is application-grounded intelligence, controlled execution, configurable processes and governed analytics designed as reusable capabilities. Compare specific mechanisms and user outcomes against relevant alternatives; no first-of-kind or superiority claim without evidence.

| Conventional experience | Intended experience |
|---|---|
| Manual navigation | JANE supplements navigation (proposed; JANE is preview only) |
| Manual coordination | Configurable workflow steps (planned) |
| Developer-dependent changes | Supported user configuration |
| Fixed reporting | Governed self-service analytics (planned) |
| Manual search | Contextual matching and explanations |

## 11. Product and technical readiness
Previously described engineering foundation: React, Laravel, background processing, plugins/integrations, organization-level data isolation, SaaS or dedicated deployment options, authentication and audit. Verify current architecture, test counts, deployment and controls against engineering sources.

### Evidence plan
Use actual screenshots of agent and manager workspaces, lead capture, follow-up, property viewing, approvals, calendar and dashboards. Annotate visible functionality. Record build/version, date, scenario, inputs, expected and observed outputs. Remove personal data. Label mockups and conceptual diagrams.

| Capability | Current evidence status |
|---|---|
| CASMIQ application | Functional prototype / MVP in staging at staging.casmiq.uk; revalidate individual features before export |
| Built-in workflows and reporting | Previously documented; revalidate |
| MJETHRO-AI | Independent platform in development preview; not live in CASMIQ |
| JANE | Preview branches only; not deployed in CASMIQ |
| Workflow Studio | Independent platform in development preview; not in production, not connected to CASMIQ. Several Studio screens still show simulated data. [Evidence](../../products/workflow-studio/06-READINESS-AND-VALIDATION.md) |
| Report Studio and generative analytics | Planned / development initiative |
| Intelligent matching and ML | Proposed unless demonstrated |

### Shared engineering
Document actual service boundaries, APIs, events, domain adapters, background jobs, data management, tenancy, deployment, monitoring, scalability and automated tests. External AI API integration may be an initial approach; verify provider, hosting and architecture before asserting specifics. Reusable technology should have documented contracts, testable behavior and clear ownership.

## 12. Community impact and future opportunities
### Accessibility and productivity
Natural-language interaction may reduce interface complexity; configurable workflows may reduce repetitive coordination; accessible reporting may reduce reliance on specialists. Validate through user testing and measured comparisons. Filipino and Taglish interaction is an opportunity, not an established capability unless tested.

### MSME enablement and customer welfare
Small enterprises may lack dedicated automation or analytics teams. Reusable configurable technologies may improve access to these capabilities. More consistent follow-ups and transparent recommendations may benefit customers, subject to accuracy, privacy and professional judgment.

### Beyond real estate
Potential domains: customer service (inquiry handling), MSMEs (requests and approvals), retail (recommendations and analytics), professional services (coordination and reporting). These are illustrative opportunities, not confirmed deployments. Independent engine commercialization depends on maturity, integration readiness and demand.

## 13. Validation, responsible technology and roadmap
### Measurement
Establish baseline, sample, test period and actual results. MJETHRO-AI: intent accuracy, task success, permission enforcement, latency and cost. Workflow Studio: reliability, manual steps removed, configuration time. Report Studio: numerical accuracy, preparation time and reproducibility. Matching: hard-constraint compliance, relevance and explanation quality. CASMIQ: adoption, follow-up timeliness and operational efficiency. No achieved metrics are asserted here.

### Security, privacy and ownership
Enforce backend authorization, tenant boundaries, authentication, audit, validated tool inputs and human confirmation where needed. Consider Philippine Data Privacy Act obligations, external AI provider data handling, retention and customer privacy. Protect credentials outside documentation. Test unauthorized access and prompt-injection resistance. Identify CrisHub-developed components separately from frameworks, libraries and model providers; verify licenses and IP claims.

### Proposed milestone sequence
1. Revalidate the CASMIQ staging foundation and prepare production release and pilots.
2. Complete and validate the CASMIQ AI adviser on sample data.
3. Separately, demonstrate JANE retrieval and controlled execution in preview, and evaluate any MJETHRO-AI integration.
4. Complete the Workflow Studio screens and prototype configurable reporting experiences.
5. Validate integrated scenarios and matching.
6. Strengthen reusable interfaces, security, testing and documentation.
7. Evaluate pilots and additional industry applications.

Sequence is a working proposal, not a committed release schedule.

## Closing
CASMIQ is where the technology journey begins, not where it ends. CrisHub aims to develop reusable intelligence, automation and analytics that make business operations more accessible and adaptable. The strength of the portfolio will depend on clear mechanisms, authentic demonstrations and measurable outcomes.

## Publication notes
Use the [editorial guide](../EDITORIAL-AND-DESIGN-GUIDE.md) and [master context](../MASTER-CONTEXT.md). Sanitized staging screenshots and verified engineering details remain to be incorporated in the placeholders above. All architecture diagrams above are proposed logical designs. Funding applications and internal feedback remain non-public.
