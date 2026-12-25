# MJETHRO-AI: master context

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current summary. The numbered documents take precedence |
| Implementation status | Development preview |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9` |
| Related | [Index](README.md) and documents 01 to 07 |

This page gives a new team member, evaluator or AI assistant the context needed to work with the documentation. It summarizes; it does not define.

## Background

The product began as MIA (Memory & Intelligence Assistant) and received its present name in December 2026: **Multi-agent Junction for Expert Task Handling, Reasoning and Orchestration**. Its repository starts on 2026-12-08. The need came from CASMIQ, CrisHub's business platform for real estate sales: users need help that understands both their work and the application, without giving an AI unrestricted access.

## Identity

- **MJETHRO-AI** is the reusable technology platform.
- **JANE** is a user-facing real estate agent that it is designed to power.
- **CASMIQ** is the business platform intended to be the first to integrate them.
- Other agents and applications may use the platform later.

## Direction and philosophy

Applications own business truth, rules and permission. MJETHRO-AI owns intelligence, knowledge coordination and controlled orchestration. Agents own expertise. The model may request; the platform checks; the application decides; a person approves changes. Start simple, and add technology when evidence supports it. → [01](01-PURPOSE-AND-VISION.md)

## Core capabilities

| Status | Capabilities |
|---|---|
| **Implemented** (tested, synthetic data) | Conversation runtime, agent release control, skills, context, model access and cost limits, governed knowledge, tool control, identifier grounding, file reading |
| **Prototype** | Memory, approval, document generation, workflow drafts, host interaction, traces and evaluation, recommendations |
| **In development** | Agent personality, CASMIQ integration |
| **Planned** | Agent delegation, shared multi-application foundation |
| **Conceptual** | Predictive models, voice, web research |

Definitions: [02](02-DESIGN-AND-SPECIFICATIONS.md#2-capability-catalog). Authoritative status: [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix).

## Primary innovations

1. Permission as an intersection of user, organization, agent, capability and application.
2. A check of where every record identifier came from.
3. Approval bound to one exact change.
4. Knowledge with ownership, evidence and access control before ranking.
5. Application knowledge kept separate from authority.
6. Teachable procedures that cannot grant permission.
7. Release records for agent behavior.

## Architecture in brief

One modular Python service receives a request, identifies the user and application, selects a skill, assembles permitted context, calls one chosen model, checks each tool request and returns a sourced answer. Knowledge uses SQLite full-text search. Tools use the Model Context Protocol. Providers are OpenAI (exercised live), Anthropic and xAI (not yet verified live). Traces and approvals are still held in memory, so the service runs as one instance. → [03](03-ARCHITECTURE-AND-TECHNOLOGY.md), [04](04-PROCESS-AND-DESIGN-FLOWS.md)

## Integration relationships

| Product | Relationship | Status |
|---|---|---|
| CASMIQ | First integrating application | In development; simulated application only |
| JANE | First specialist agent | Draft profile; name used on a controlled preview |
| Workflow Studio | Possible workflow execution | Proposed |
| Report Studio | Possible source of official metrics and reports | Proposed |

## Key decisions

Own the agent loop; modular single service; no direct application database access; no automatic provider change; word-based retrieval and rule-based routing first; exact approval; separate "unknown" outcome; application catalog separate from platform registry. Shared database, workflow executor and shared foundation remain open. → [03, section 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-architecture-decisions)

## Current status

- `main`: 907 tests passed, 2 skipped, on 2026-12-25.
- Candidate: 1,496 passed, 2 skipped, not merged.
- Tests use mock or scripted models. Live answer quality is not established.
- No production use, no approved agent, no measured customer result.

## Current priorities

1. Review the candidate.
2. Verify read-only CASMIQ integration on staging.
3. Make approval and audit durable, with a usable approval screen.
4. Evaluate live answers, including Filipino and Taglish.
5. Complete JANE's review.

→ [05](05-IMPLEMENTATION-PLAN.md)

## Roadmap direction

Trusted read-only connection → controlled changes → JANE pilot → shared foundation and second application → workflows and specialist agents. No date is committed. → [07](07-ROADMAP.md)

## Known limitations

Synthetic business data; temporary approvals, traces and audit; no approval screen in the preview; one service instance; no workflow execution; keyword-based selection and retrieval; memory not fully separated by application; no production identity, load evidence or external security review.

## Main open questions

1. Pilot or shared foundation first?
2. Who approves JANE, and with what evidence?
3. Which component will execute workflows?
4. Which durable store and hosting approach will be used?
5. What commercial model applies?
6. Which milestone scheme is authoritative?

## Document guide

| Question | Document |
|---|---|
| Why does it exist, and for whom? | [01 Purpose and vision](01-PURPOSE-AND-VISION.md) |
| What should it do? | [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) |
| How is it built? | [03 Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) |
| How does work move through it? | [04 Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) |
| What must be built next? | [05 Implementation plan](05-IMPLEMENTATION-PLAN.md) |
| What works, and how do we know? | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Where is it going? | [07 Roadmap](07-ROADMAP.md) |
