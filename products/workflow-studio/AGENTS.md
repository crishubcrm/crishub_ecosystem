# Instructions for contributors and AI assistants: Workflow Studio documentation

Read the [ecosystem instructions](../../AGENTS.md) and the [documentation policy](../../DOCUMENTATION-POLICY.md) first. They take precedence. Then read [MASTER-CONTEXT.md](MASTER-CONTEXT.md).

## What this directory is

The public product and technology documentation of Workflow Studio. It is a maintained knowledge base. The source code is in separate, private repositories.

## Rules

1. **Keep five things apart:** fixed workflows in CASMIQ, configurable mechanisms in CASMIQ, reusable CASMIQ components, the Workflow Studio platform, and the future independent product. See [01, section 1.3](01-PURPOSE-AND-VISION.md#13-five-things-that-must-not-be-confused). A working CASMIQ function is never evidence for a Workflow Studio capability.
2. **Status comes from evidence.** Use only the six labels in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix). A definition field, a menu entry, a catalog item or a simulated screen does not make a capability "Implemented".
3. **Do not describe Workflow Studio as deployed in CASMIQ or in production.** Label every integration as proposed until a joint test shows otherwise.
4. **Keep responsibilities apart.** Workflow Studio owns orchestration, execution state, process rules and accountability. MJETHRO-AI owns intelligence. JANE communicates. Report Studio presents. The application owns its records and permissions. AI output never bypasses authorization, rules, validation or human approval.
5. **Keep the core free of real estate terms.** Industry examples belong in scenarios, templates and connectors.
6. **Do not claim novelty** for visual automation, rules, events or approvals. Describe the mechanism.
7. **Never invent** test results, measurements, customers, dates, staffing or screenshots. Write "none", "not measured" or "open".
8. **Public repository.** Do not publish credentials, server addresses, access instructions, personal data, account or project identifiers, internal file-and-line findings or text copied from private documents. Describe in new words and link to a private source by title when useful.
9. **One home per fact.** Status in 06, plan and open questions in 05, direction in 07, specification in 02, structure and decisions in 03, behavior in 04, reasons in 01. Elsewhere, summarize in one line and link.
10. **Use the identifiers** listed in the [README](README.md#identifiers). Do not reuse a retired number.
11. **Label diagrams.** The caption says whether a diagram shows current or proposed behavior.
12. **Do not change application source code** as part of documentation work.

## Updating after a source change

1. Read the current revision of the source and record it in the metadata of each changed document.
2. Run the relevant tests, or write that they were found but not executed.
3. Update 06 first: status, evidence, limitation, gap.
4. Update the specification, architecture or flow that changed.
5. Update 05 and 07 if a package, question or gate moved.
6. Update [MASTER-CONTEXT.md](MASTER-CONTEXT.md) and the [README](README.md) last.
7. If documents and source disagree, record it in [06, section 9.2](06-READINESS-AND-VALIDATION.md#92-differences-between-documents-and-source).
8. Add a line to the [document history](releases/README.md).

When a new capability appears, cover it in all relevant documents: reason (01), specification (02), structure (03), flow (04), work (05), evidence (06), direction (07), with the same identifier.

## Checks before committing

- All relative links and heading anchors resolve.
- All Mermaid diagrams render.
- Screenshots show synthetic data only, and the caption says what is simulated.
- No secret, address, personal data or private text was added, including in file names, image metadata and the commit message.
- Revision date and source revision are current.
- The product index in [products/README.md](../README.md) still agrees.
