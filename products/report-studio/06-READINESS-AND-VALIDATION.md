# 06 — Readiness and validation
Status: initial evidence plan; no tests executed for this document.

## Current position
CASMIQ has historically documented reporting capabilities. The founder states the codebase is prepared for eventual Report Studio separation. Exact reusable components and readiness remain unverified. Ecosystem policy identifies Report Studio as planned/development, not a deployed production module.

| Capability | Status | Evidence required |
|---|---|---|
| Existing CASMIQ reporting | Historical documentation; revalidate | Current screenshots, source revision, repeatable run |
| RS-01 to RS-05 | Proposed scope / verify existing foundations | Catalog, definition, execution and UI evidence |
| RS-06 | Proposed integration | Structured intent and grounded explanation tests |
| RS-07 | Proposed | Schedule and delivery evidence |
| RS-08 | Founder-stated preparation; verify | Dependency map, contracts and portability test |

## Validation suite
Use synthetic fixtures with known totals, nulls, duplicates, overlapping joins, date boundaries, zero denominators and multiple tenants. Compare against independently calculated expected values. Test unauthorized fields, cross-tenant access, export permissions, cache isolation, invalid definitions, timeout, cancellation, schema changes and reproducibility. For AI, test ambiguous terms, Taglish questions, malformed outputs, prompt injection in data and unsupported claims. Distinguish discovered tests from executed tests.

## Demonstration protocol
Record version, role, dataset, definition, steps, expected and observed outputs, screenshots, limitations and pass/fail. Demonstrate existing fixed report first; then configurable report and AI assistance only when available. Label conceptual mockups clearly.

## Metrics
Measure calculation correctness, intent-to-definition accuracy, report creation time, task completion, query latency, failure rate, accessibility, resource cost and developer effort. Establish baseline, sample, target and observed result separately. No measured improvements or customer adoption are asserted.

## Publication evidence
Use approved screenshots with synthetic or redacted data, public-safe revision references and release notes. Never expose private source, customer records or credentials.