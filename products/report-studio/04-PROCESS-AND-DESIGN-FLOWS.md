# 04 — Process and design flows
Status: proposed flows and illustrative scenarios.

## Executive IPO
```mermaid
flowchart LR
 I[Question or report configuration] --> P[Interpret and validate]
 C[Approved data and metric catalog] --> P
 P --> Q[Authorize and calculate]
 Q --> O[Charts, tables and insights]
 O --> S[Save or export if authorized]
```

## Natural-language flow
```mermaid
sequenceDiagram
 participant U as User
 participant A as MJETHRO-AI adapter
 participant R as Report Studio
 participant H as Host data adapter
 U->>A: Business question
 A->>R: Candidate structured definition
 R->>R: Validate semantics and permissions
 alt Ambiguous or invalid
 R-->>U: Clarification or correction
 else Valid
 R->>H: Authorized bounded query
 H-->>R: Approved data
 R->>R: Deterministic calculation
 R-->>U: Result, chart and provenance
 end
```

## Design lifecycle
Draft → validate → preview → revise → save version → publish/share if authorized → execute → retire. A published definition version remains identifiable; changing it creates a new version. Access is checked at run time, not frozen at publication.

## Execution lifecycle
Request → validate → authorize → plan → execute → calculate → render → record outcome. On timeout, cancel or offer bounded retry; on missing data, disclose incompleteness; on authorization failure, do not reveal restricted metadata. Expensive jobs may queue with explicit pending/running/completed/failed/cancelled states.

## Individual IPOs
RS-01: domain metadata → semantic validation → approved catalog. RS-02/03: user choices → definition validation/versioning → reusable report. RS-04: approved definition and data → bounded deterministic calculation → typed result. RS-05: typed result → chart mapping → accessible visualization. RS-06: question → intent and clarification → candidate definition; computed result → grounded explanation. RS-07: schedule and recipients → reauthorization/run → approved delivery. RS-08: host contract → adapter mapping → reusable dataset access.

## Demonstration scenarios
A: monthly team performance, with explicit date and metric definitions. B: manager changes grouping from team to agent; access policy may limit detail. C: workflow approval turnaround report using proposed execution records; distinguish completed and pending cases. D: JANE asks for a report via proposed integration; no direct database access. For each record actors, inputs, expected output, alternative paths, errors, evidence and status. Use synthetic data until approved demonstrations exist.