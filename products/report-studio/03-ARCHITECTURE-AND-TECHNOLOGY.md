# 03 — Architecture and technology
Status: proposed logical architecture, not as-built.

```mermaid
flowchart TD
 U[Business user] --> D[Report designer]
 J[JANE or host interface] --> A[AI interpretation adapter]
 A --> V[Definition validator]
 D --> V
 C[Semantic catalog] --> V
 V --> P[Policy and query planner]
 H[Host authorization and data adapter] --> P
 P --> E[Deterministic calculation engine]
 E --> R[Typed result and provenance]
 R --> Z[Visualization and export]
 R --> A2[Optional AI explanation]
 P --> L[Audit and observability]
```

## Responsibilities and contracts
Designer manages interaction; catalog describes approved datasets and metric semantics; validator rejects invalid definitions; planner translates validated intent to bounded queries; host adapter enforces domain access; engine calculates results; renderer presents typed results; AI adapter proposes definitions and explanations, never authoritative totals. Definition store maintains versions and ownership. Execution records include definition version, time window, freshness and outcome.

## Separation strategy
First inventory existing CASMIQ reporting seams. Prefer logical module boundaries and contract tests before independent deployment. Host-specific mappings and authorization remain adapters; reusable definition, validation and rendering mechanisms should avoid direct dependencies on real estate entities. Evaluate embedded module, shared library and independent service against latency, operational cost, security and portability. No stack or deployment topology is selected here.

## Data correctness and governance
Define metric grain, join cardinality, deduplication, time zone, currency and null semantics. Prevent fan-out double counting. Enforce tenant, row and field restrictions at authoritative backend boundaries; cache keys include access scope and definition version; invalidate on policy changes. Exports and scheduled delivery must recheck authorization. Limit query complexity, result size and runtime. AI receives only authorized minimum context; validate structured output, treat retrieved text as untrusted, and prohibit unrestricted generated SQL.

## Reliability
Use cancellation, bounded retries for transient reads, explicit failure states, freshness indicators and audit records. Evaluate asynchronous jobs for expensive reports, cache invalidation, snapshot consistency, schema evolution and resource isolation. Measure query latency, error rates and AI cost separately.

## Decisions to resolve
Catalog representation; query abstraction; metric ownership; storage and versioning; live versus snapshot data; rendering library; adapter contract; deployment boundary; AI provider integration. Record options, rationale, consequences and evidence before selecting. Distinguish third-party libraries from CrisHub engineering.