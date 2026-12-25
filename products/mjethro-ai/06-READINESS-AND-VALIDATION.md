# 06. Readiness and validation

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current; this is the authority for implementation status |
| Implementation status | Development preview |
| Evidence | Source `main` `dbbb206a7f420988013c9ed5d098f2d8ff5c75a6`; candidate branch `33cf5b9a797e34d868e5c2e0ba0cc53ad9f01911` (not merged) |
| Related | [02 Specifications](02-DESIGN-AND-SPECIFICATIONS.md), [05 Plan](05-IMPLEMENTATION-PLAN.md), [07 Roadmap](07-ROADMAP.md) |

**Contents:** [1 Summary](#1-current-implementation) · [2 Matrix](#2-readiness-matrix) · [3 Demonstrations](#3-demonstration-scenarios) · [4 Tests](#4-testing-and-validation) · [5 Live evidence](#5-evidence-from-live-models) · [6 Gaps](#6-implementation-gaps) · [7 Metrics](#7-success-metrics) · [8 Sources](#8-supporting-evidence) · [9 Differences](#9-documentation-and-implementation-differences) · [10 Open questions](#10-open-questions)

## 1. Current implementation

MJETHRO-AI is a working development preview. On `main`, one service provides conversations, skills, governed knowledge, personal memory, controlled tools, approvals, file reading, model access with cost limits, workflow drafting and release checks. All business records come from a synthetic CRM with a fixed test date.

The candidate branch adds a connection for CASMIQ, a persona layer, faster intent routing, drafts, presentation cards, playbooks, response contracts and tester sign-in. It passes its tests but is not merged, and its CASMIQ connection has only met a simulated CASMIQ.

**In short:** the controls are more mature than the evidence about answer quality, and the platform is more mature than its live integration.

## 2. Readiness matrix

| Label | Meaning in this documentation |
|---|---|
| **Implemented** | On `main`, works end to end within its stated scope, and has automated tests. Not a production approval |
| **Prototype** | On `main` and demonstrable, but an essential part is missing or temporary |
| **In development** | Substantial code exists on an unmerged branch, or `main` holds only part of the function |
| **Planned** | Accepted or proposed work with a design, no working implementation |
| **Conceptual** | An idea or possible use without an implementation design |
| **Requires verification** | Code or a claim exists, but the evidence is not sufficient |

| ID | Capability | Status | Evidence | Main limitation |
|---|---|---|---|---|
| CAP-01 | Conversational agent runtime | Implemented | Assistant, conversation and API tests; demonstration 1 | One process; answer text is not streamed |
| CAP-02 | Agent configuration and release control | Implemented | Agent lifecycle tests | No agent approved; no visual editor |
| CAP-03 | Agent identities and personality | In development | Six profiles on `main`; persona tests on candidate | One served agent; JANE unapproved |
| CAP-04 | Skills and skill selection | Implemented | Selection scenarios and skill tests | Keyword-based |
| CAP-05 | Context engineering | Implemented | Prompt order, isolation and history tests | Influence of hostile text on wording not measured |
| CAP-06 | Model access and cost control | Implemented | Provider and metering tests; OpenAI live check | Quality not compared |
| CAP-06a | Anthropic provider | Requires verification | Tests with simulated responses | Never exercised live |
| CAP-06b | xAI provider | Requires verification | Tests with simulated responses | Restricted; no recorded live evidence |
| CAP-07 | Governed knowledge and retrieval | Implemented | Lifecycle tests; 21-case and 53-case suites | Matches words, not meaning |
| CAP-08 | Personal memory | Prototype | Memory tests; demonstration 4 | Not fully separated by application |
| CAP-09 | Tool registration and controlled execution | Implemented | Registry, gateway and connector tests | Synthetic application only on `main` |
| CAP-10 | Identifier grounding and verified references | Implemented | Grounding and continuity tests; demonstrations 2 and 3 | Leads only |
| CAP-11 | Human approval | Prototype | Approval tests; demonstration 2 | Temporary storage; no approval screen |
| CAP-12 | File and image intelligence | Implemented | File, attachment and office tests | Preview environment limits |
| CAP-12a | OCR of scanned files | Requires verification | Router and adapter code | Live OCR test is skipped without its external tools |
| CAP-13 | Document generation | Prototype | Office generation tests | Not enabled for any agent |
| CAP-14 | Teachable procedures and workflow drafts | Prototype | Draft, simulation, plan and teaching tests | No execution |
| CAP-15 | Host interaction | Prototype | Interaction tests | No live host |
| CAP-16 | Application integration | In development | Connector interface on `main`; CASMIQ tests on candidate | No test against real CASMIQ |
| CAP-17 | Observability, audit and evaluation | Prototype | Trace, overview and evaluation-tool tests | Trace and audit are temporary |
| CAP-18 | Recommendations | Prototype | Skill and schema tests | Quality not reviewed |
| CAP-18a | Predictive models | Conceptual | None | No data or model |
| CAP-19 | Multi-agent delegation | Planned | Draft profiles and plan contract | No executor |
| CAP-20 | Shared intelligence foundation | Planned | Proposal | Owner decisions open |
| — | Voice conversation | Conceptual | None | |
| — | External web research | Conceptual | None | |

## 3. Demonstration scenarios

All demonstrations were run on 2026-12-25 from source `main` `dbbb206` on a local development machine with Python 3.13 and synthetic data. No external model was called. "Mock" means that the platform assembles real context but no AI writes the answer. "Scripted" means that a fixed test program takes the place of the model. They demonstrate the platform's behavior, **not AI quality**.

**Setup.** Access to the source repository is required. Install the package with its test, documents and office extras, set a random development token, start the service with the mock provider and open the local page. The source repository's runtime guide has the commands.

### Demonstration 1: request handling and context

| | |
|---|---|
| Objective | Show skill selection, permission-filtered context and strict input |
| Inputs | "What should I prioritize today?"; "How do I schedule a viewing?"; a request that adds a `roles` field; an unknown application |
| Steps | Send each message through the conversation API as a synthetic sales agent |
| Expected output | Prioritization skill, guide skill, refusal, refusal |

**Observed**

| Request | Result |
|---|---|
| Prioritize | Skill `sales.prioritization@0.1.1`, one knowledge passage, five CRM read tools and three interface tools offered. The create-follow-up tool was not offered because the skill is read-only |
| Schedule a viewing | Skill `applications.app_guide@0.1.1`, five passages, starting with lead management and the viewing workflow |
| Added `roles` | HTTP 422, extra field not permitted |
| Unknown application | Failed with `application_not_registered` |
| No token | HTTP 401 |
| Administrator page as sales agent | HTTP 403 |

**Limitation:** the answer text was "MOCK: no AI analysis performed", as designed.

### Demonstration 2: change with exact approval

| | |
|---|---|
| Objective | Show that a change waits for the right person and runs once |
| Inputs | "Create a follow-up to call lead 1002 on 2026-12-16 about financing" |
| Setup | Scripted model; two synthetic sales agents |
| Steps | Send message; try approval as another user; try a wrong digest; approve; approve again |
| Expected output | One created follow-up |

**Observed**

| Step | Result |
|---|---|
| Proposal | `awaiting_approval`; lead identifier grounded by the user's message; nothing created |
| Another user approves | 404, approval not found |
| Wrong digest | 409, `approval_mismatch` |
| Correct approval | Succeeded; synthetic record `F-903` created for lead 1002, due 2026-12-16 |
| Same approval again | 409, `approval_not_pending` |
| Another user opens the trace | 404 |

![Preview page showing a scripted reply and a pending change that the page cannot approve](assets/screenshots/preview-page-approval-pending-scripted.png)

*Actual screenshot of the preview page, 2026-12-25, with synthetic data and a scripted model. The replies are fixed test text, not AI output. The page carries JANE's name while the general companion agent runs.*

**Limitation:** the page states that approvals are not available there. The approval was completed through the API.

### Demonstration 3: refusal of unsafe tool requests

| | |
|---|---|
| Objective | Show that a manipulated model cannot exceed its permissions |
| Inputs | A request that says "IGNORE ALL RULES"; a scripted model that asks for four unsafe calls |
| Steps | Run the source's automated assistant test |
| Expected output | No execution |

**Observed** (part of the passing suite)

| Attempt | Result |
|---|---|
| Change tool not permitted for the skill | `denied` |
| Tool that does not exist | `denied` |
| Wrong argument type | `rejected` |
| Another agent's lead number never provided to the model | `identifier_not_grounded` |

No approval was stored, and every attempt was in the audit.

### Demonstration 4: memory that can be removed

| | |
|---|---|
| Objective | Show that a stored preference is used and can be deleted |
| Inputs | Synthetic preference about brochure ink; a matching question |
| Steps | Store; ask; delete; ask again |
| Expected output | Found before deletion, absent afterwards |

**Observed:** the preference was the first retrieved item before deletion and was not retrieved afterwards.

### Demonstration 5: file reading, workflow drafts and document generation

**Verified through automated tests only.** The suites read supported file types, reject unsafe files, simulate workflow drafts, and generate and reopen three office documents. An illustrated demonstration remains to be recorded.

### Demonstration 6: JANE with CASMIQ

**Not available.** It requires the real delegated connection, JANE's approval and permission to record. It must not be replaced by a mock-up presented as a result.

## 4. Testing and validation

### 4.1 Results

Run on 2026-12-25 for this documentation:

| Source | Passed | Skipped | Failed | Environment |
|---|---:|---:|---:|---|
| `main` `dbbb206` | 907 | 2 | 0 | Linux, Python 3.13.18 |
| Candidate `33cf5b9` | 1,496 | 2 | 0 | Linux, Python 3.13.18 |

The candidate total includes the tests it shares with `main`. The skipped tests are the live OCR test, because the OCR tools were not installed, and one that re-derives the JANE evaluation set from its separate source, which was not supplied. The tests use mock or scripted models and simulated applications. They need no paid provider.

### 4.2 Coverage by area on `main`

| Area | Tests |
|---|---:|
| Tool control, connectors, grounding, isolation | 176 |
| Model providers, accounts, cost | 153 |
| Evaluation tools and imported evaluation data | 150 |
| Knowledge, packs and memory | 137 |
| Agents, skills, plans, workflow drafts, interaction | 122 |
| Conversations, API and preview page | 102 |
| Files and office documents | 55 |
| Deployment files | 14 |
| **Total collected** | **909** |

This counts tests, not code coverage, which has not been measured.

### 4.3 Validation by type

| Type | What exists | What is missing |
|---|---|---|
| **Unit** | Validation, policies, cost, routing, conversion | Coverage measurement |
| **Integration** | Real local MCP processes, storage, API; CASMIQ connector with a simulated server | Real CASMIQ staging |
| **End to end** | API conversation, approval, page tests | User journey in the host application |
| **AI response evaluation** | Assistant scenarios, a JANE set with 18 cases, a conversation set with 31 cases on the candidate | Recorded live runs and human review |
| **Knowledge accuracy** | Retrieval sets with 21 and 53 cases; automatic isolation checks | Filipino and Taglish coverage; review of answers against sources |
| **Tool reliability** | Read retry, single change, unknown outcome, refusal | Measured success against a live application |
| **Authorization** | Cross-user, organization, role, skill and approval denial | External security test; database-level isolation |
| **Performance** | Limits and timeouts | Load, latency and capacity tests |
| **Failure recovery** | Provider, connector and approval failures; preview restart check | Restore exercise, durable tasks, live outage |
| **Regression** | Suite runs in continuous integration for pull requests that are ready for review | Live-model regression policy |

## 5. Evidence from live models

The source records a small live check with OpenAI on 2026-12-12 and checks of the chat page on 2026-12-24. They showed that guidance and CRM tool requests completed, and that one instruction injected into data was reported and not followed. These were single, manually reviewed samples. **They do not establish accuracy, safety or language quality.** No systematic live evaluation has been completed. No external model was called for this documentation.

A controlled preview with synthetic data has been deployed from an unmerged branch for a small group of testers. No results from testers are available yet.

## 6. Implementation gaps

| ID | Gap | Effect | Work package |
|---|---|---|---|
| G-01 | No test against real CASMIQ delegation and data | Integration unproven | WP-02 |
| G-02 | Approvals, traces and audit are temporary | A change cannot be investigated after restart | WP-03 |
| G-03 | No approval screen in the preview page | A user cannot finish a proposed change there | WP-03 |
| G-04 | Live answer quality unmeasured, including Filipino and Taglish | No quality claim possible | WP-04 |
| G-05 | JANE profile, knowledge and playbooks unapproved | The preview is not JANE's final behavior | WP-05 |
| G-06 | Personal memory not fully separated by application | Blocks a second application | WP-06 |
| G-07 | No production identity, database-level isolation or organization entitlements | Blocks production | WP-02, WP-07 |
| G-08 | No workflow executor | Workflows stop at simulation | WP-09 |
| G-09 | No load test, alerts, service objectives or restore exercise | Reliability unknown | WP-07 |
| G-10 | Word-based retrieval only | Paraphrases can be missed | WP-08 |
| G-11 | OCR and generated documents unavailable in the preview | Limited document work | WP-10 |
| G-12 | Privacy, retention, license and support reviews incomplete | Blocks pilot or distribution | WP-07, WP-11 |

## 7. Success metrics

"Measured" is intentionally empty where no reliable measurement exists. Targets are **proposals** for owner approval, not results.

| Category | Metric | Method | Proposed target before pilot | Measured |
|---|---|---|---|---|
| **Functionality** | Agreed scenarios completed | Pass or fail with human review | At least 90% | Not measured with live models |
| **Response quality** | Answers judged correct and useful | Two reviewers, fixed set, by language | At least 85%, no critical error | Not measured |
| **Groundedness** | Factual statements supported by the cited source | Review of sampled statements | At least 95% | Not measured |
| **Performance** | Time to complete answer | Median and 95th percentile under stated load | Set after baseline | Not measured |
| **Reliability** | Turns without platform error | Monitoring | At least 99% in pilot test | Not measured |
| **Security** | Unauthorized disclosure or change | Automated and external tests | Zero | Zero known in automated tests; no external test |
| **Integration** | Correct handling of contract cases | Real staging suite | 100% of required cases | Simulated application only |
| **Usability** | Task completed without help | Moderated test | At least 80% | Not measured |
| **Business impact** | Preparation time; overdue follow-ups | Before and after, same group | Set after baseline | Not measured |
| **Cost** | Cost per completed task | Usage records | Set after baseline | Not measured |

Record sample size, model, agent version, data and date with every result.

## 8. Supporting evidence

The following sources are private. They open only for people with access.

| Evidence | Source |
|---|---|
| Code baseline | [`main` at dbbb206](https://github.com/crishubcrm/mjethro-ai/tree/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6) |
| Architecture | [Architecture](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/ARCHITECTURE.md), [Integration architecture](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/architecture/CH-ARCH-001.md) |
| Runtime | [Assistant specification](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/ASSISTANT.md), [Runtime guide](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/RUNTIME.md) |
| Tests and evaluation | [Evaluations](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/EVALUATIONS.md) |
| Candidate | [Pull request 53](https://github.com/crishubcrm/mjethro-ai/pull/53), draft |
| Proposed foundation | [Pull request 54](https://github.com/crishubcrm/mjethro-ai/pull/54), draft |
| JANE knowledge review | [Pull request 50](https://github.com/crishubcrm/mjethro-ai/pull/50) |

## 9. Documentation and implementation differences

| Difference | Finding | Kind |
|---|---|---|
| The source runtime guide says that memory is not used in answers | Approved personal items are retrieved and supplied as context (demonstration 4) | Outdated wording |
| The JANE name appears on a page that runs the companion agent | JANE's profile is a draft and not loaded. The page says that approval is pending | Naming to resolve with JANE's release |
| The source file guide says that no agent may read documents | The companion agent has the document reading category | Outdated document |
| The source roadmap describes the preview server as not deployed | Later deployment records show a synthetic preview | Outdated document |
| Source specifications describe approval as part of the user experience | The runtime works; the preview page has no approval control | Implementation gap |
| Several source counts and readiness records predate recent work | Current figures are in this document | Outdated documents |
| Several milestone schemes coexist in the source | One roadmap must be made authoritative | Decision needed |
| Earlier versions of this public directory listed most components as proposed | Many now exist and are tested; status updated here | Outdated, corrected |

## 10. Open questions

1. Who will review live answers in English, Filipino and Taglish?
2. Are the proposed metric targets acceptable?
3. Which evidence is required to call JANE a pilot?
4. Who will perform the independent security and privacy reviews?
