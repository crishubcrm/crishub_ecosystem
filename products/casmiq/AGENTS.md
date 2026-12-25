# Instructions for work on the CASMIQ documentation

These instructions apply to `products/casmiq/`, for people and AI assistants. They add to the repository's [AGENTS.md](../../AGENTS.md) and [documentation policy](../../DOCUMENTATION-POLICY.md), which take precedence.

## Before you edit

1. Read [MASTER-CONTEXT](MASTER-CONTEXT.md) and the primary document for the subject.
2. Verify a product claim in the current CASMIQ source, contracts, tests or a running build. An older document is not evidence.
3. Record the revision that you used. If lines differ, name the line.
4. This repository is **public**. The CASMIQ source repository is **private**.

## Document ownership

| Subject | Authoritative document |
|---|---|
| Identity, users, problems, innovation, differentiation | 01 |
| Capabilities, rules, use cases, non-functional requirements | 02 |
| Structure, technology, data, AI boundary, decisions | 03 |
| Flows and state models | 04 |
| Work packages, integration plans, phases, traceability | 05 |
| Status, evidence, tests, screenshots, metrics | 06 |
| Direction and classification | 07 |
| Consolidated context | MASTER-CONTEXT, never the only place of a fact |

Do not add a second document for a subject that has one. Do not split documents without a need.

## Capability identifiers

- Format `CAS-<group>-<number>`, defined in [document 02](02-DESIGN-AND-SPECIFICATIONS.md#2-capability-catalog).
- An identifier is never used again for something else. New capabilities receive the next number.
- When a status changes, update 02 (catalog and specification), 06 (matrix, chart and totals), 07 and MASTER-CONTEXT in the same change.
- Work packages use `WP-nn`, decisions `AD-nn`, business rules `BR-nn`, open questions `Qn`. The numbers are unique in the set.

## Status vocabulary

Implemented, Prototype, In development, Planned, Conceptual, Requires verification. The definitions are in [document 02](02-DESIGN-AND-SPECIFICATIONS.md#1-how-to-read-this-specification). "Implemented" requires code on the main line and automated tests. It never means production.

## Names

- **CASMIQ** in capitals. Positioning: "Intelligent business operations, starting with real estate."
- **MJETHRO-AI** is the engine. **JANE** is the agent that people talk to. Do not exchange them.
- JANE serves people who work in the sales CRM. Do not call it customer-facing. The agent for a possible customer-facing assistant is not decided.
- **Built-in automation** is not **Workflow Studio**. The **in-app Report Studio** is not the standalone **Report Studio** product.
- Do not call keyword matching, rules or templates "AI".

## Never publish

- Credentials, keys, tokens, configuration names or values, server addresses and paths, account identifiers.
- Exact schemas, source file locations or a list of open security weaknesses.
- Names, contact details or requirements of real customers, prospects or employees.
- Invented customers, results, benchmarks, dates or commitments.
- Text copied from non-public documents without approval of the owner.

## Screenshots

- Use only actual screens with fictional data. Look at each image at full size before adding it.
- Record revision, date and mode in [assets/README.md](assets/README.md).
- Label scripted or simulated behaviour in the caption.
- Conceptual pictures belong in `assets/illustrations/` and carry the word "Concept".

## Writing

- Clear, plain and exact. Short sentences. No promotional adjectives or claims of superiority.
- State intended value and measured value separately.
- For each innovation explain the problem, the approach, the engineering, the alternatives, the reasons and the trade-offs.
- Prefer a Mermaid diagram with a table over a long description. Begin with an overview.

## Before you commit

1. Check relative links and anchors.
2. Render every Mermaid diagram.
3. Compare identifiers, statuses and totals in all documents.
4. Search the change for private information, also in image content, file names and the commit message.
5. Update version, revision date and source revision in the header of each changed document.
6. Do not edit `startup-submission/` or another product's directory as part of a CASMIQ change.
7. Do not change CASMIQ application source code as part of documentation work.
