> Historical baseline. For current proposed design see [03-ARCHITECTURE-AND-TECHNOLOGY.md](03-ARCHITECTURE-AND-TECHNOLOGY.md).

# Report Studio — Logical architecture

Status: proposed architecture, not an as-built specification.

## Responsibilities
Governed configurable reporting and AI-assisted analytics technology.

## Components
Report designer, semantic catalog, definition validator, query planner, calculation engine, visualization, AI interpretation.

## Processing flow
Question or configuration → definition → validation → authorized query → calculation → visualization → interpretation.

## Data and contracts
Core concepts: Dataset, metric, dimension, filter, report definition, query, result, visualization. Define stable identifiers, ownership, lifecycle, schema versions and tenant scope. Specify request/response schemas, error codes, authentication, authorization and idempotency where applicable. Do not expose raw unrestricted data to AI services. Actual API routes, schemas and storage technologies require engineering verification.

## Reliability and security
Enforce permissions at authoritative backend boundaries. Validate inputs, isolate tenants, log outcomes, protect secrets, define timeout and retry behavior, and test recovery. Establish observability for latency, failure rates and resource costs. Document deployment topology separately after verification.

## Architecture decisions
Evaluate coupling versus reuse, synchronous versus asynchronous processing, persistence and state, integration versioning and failure isolation. Record decisions with context, options, consequences and status. Avoid asserting unverified implementation.
