# Instructions for contributors and AI assistants: MJETHRO-AI documentation

Read the [ecosystem instructions](../../AGENTS.md) and the [documentation policy](../../DOCUMENTATION-POLICY.md) first. They take precedence. Then read [MASTER-CONTEXT.md](MASTER-CONTEXT.md).

## What this directory is

The public product and technology documentation of MJETHRO-AI. It is a maintained knowledge base. The source code is in a separate, private repository.

## Rules

1. **Keep the identities apart.** MJETHRO-AI is the reusable platform. JANE is an agent. CASMIQ is a business application. Do not merge them or call one by another's name.
2. **Status comes from evidence.** Use only the six labels in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix). A specification, a plan or a passing test on an unmerged branch does not make a capability "Implemented".
3. **Do not describe MJETHRO-AI or JANE as deployed in CASMIQ.** Label integration as proposed or in development until the source shows otherwise.
4. **Never invent** test results, benchmarks, screenshots, customers, dates or resources. Write "not measured" or "open" instead.
5. **Public repository.** Do not publish credentials, server addresses, access instructions, personal data, account identifiers, internal file-and-line findings, spending limits or text copied from private documents. Describe in new words, and link to the private source by title when useful.
6. **One home per fact.** Status lives in 06, plans in 05, direction in 07, specifications in 02, structure in 03, behavior in 04, rationale for the product in 01. Elsewhere, link.
7. **Use the capability identifiers** (CAP-01 to CAP-20) and names from [02](02-DESIGN-AND-SPECIFICATIONS.md#2-capability-catalog). Do not reuse a retired identifier.
8. **Label proposed diagrams and flows** as proposed. A diagram without a label describes the source baseline.

## Updating after a source change

1. Read the current source revision and record it in each affected document's metadata table.
2. Update 06 first: status, evidence, limitations.
3. Update the specification, architecture or flow that changed.
4. Update 05 and 07 if a work package or gate moved.
5. Update [MASTER-CONTEXT.md](MASTER-CONTEXT.md) last, so that it summarizes and never leads.
6. When documentation and code disagree, record it in [06, section 9](06-READINESS-AND-VALIDATION.md#9-documentation-and-implementation-differences) and say whether the code is behind or the document is out of date.

## Checks before committing

- All relative links and heading anchors resolve.
- All Mermaid diagrams render.
- Screenshots show synthetic data only, and the caption says what produced them.
- No secret, address, personal data or private text was added, including in file names and the commit message.
- The revision date and evidence revision are current.
