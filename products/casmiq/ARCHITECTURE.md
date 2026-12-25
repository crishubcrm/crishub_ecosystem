# CASMIQ — Logical architecture

Status: proposed architecture, not an as-built specification.

## Responsibilities
Industry-facing business operations application; real estate first.

## Components
Application workspace, domain services, integration adapters, identity, audit, background processing.

## Processing flow
Lead capture → assignment → engagement → viewing → deal progression → reporting.

## Data and contracts
Core concepts: Customer inquiry, customer record, property, viewing, follow-up, approval, team, report. Define stable identifiers, ownership, lifecycle, schema versions and tenant scope. Specify request/response schemas, error codes, authentication, authorization and idempotency where applicable. Do not expose raw unrestricted data to AI services. Actual API routes, schemas and storage technologies require engineering verification.

## Reliability and security
Enforce permissions at authoritative backend boundaries. Validate inputs, isolate tenants, log outcomes, protect secrets, define timeout and retry behavior, and test recovery. Establish observability for latency, failure rates and resource costs. Document deployment topology separately after verification.

## Architecture decisions
Evaluate coupling versus reuse, synchronous versus asynchronous processing, persistence and state, integration versioning and failure isolation. Record decisions with context, options, consequences and status. Avoid asserting unverified implementation.
