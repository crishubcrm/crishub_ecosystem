# 02 — Design and specifications
Status: proposed requirements; all capability implementation statuses require verification.

## Capability specifications
| ID | Capability | Proposed behavior and acceptance |
|---|---|---|
| RS-01 | Semantic catalog | Register approved datasets, dimensions, measures, joins, units, grain, time zones and ownership. Reject incompatible joins and unauthorized fields. |
| RS-02 | Visual designer | Select dataset, metrics, grouping, filters, date range, sort and chart; preview and show actionable errors. A user can create a supported report without code. |
| RS-03 | Definition lifecycle | Draft, validate, save, version, publish, share, retire; retain provenance and recheck access on every run. |
| RS-04 | Governed execution | Validate typed definitions, plan bounded queries, apply row/field policy, calculate deterministic aggregates, return typed results and freshness. |
| RS-05 | Visualization | Table, KPI, line and bar views; units, labels, empty states, accessible alternatives and authorized export. |
| RS-06 | Generative analytics | Convert a question to a candidate definition, clarify ambiguous metrics, preview interpretation, execute only validated requests and explain actual results. |
| RS-07 | Distribution | Proposed scheduled runs and delivery; reauthorize recipients and data scope, handle failures and prevent duplicate delivery. |
| RS-08 | Integration | Host registers domain metadata and authorized data access; reusable engine does not assume real estate schema. |

## Definition model
Candidate fields: identifier, version, owner, tenant scope, dataset ID, measures, dimensions, filters, time window, sort, limit, presentation, sharing policy. Define typed operators, null handling, currency, rounding, distinct counts, denominator and zero handling. A report definition is not executable arbitrary SQL. Validate schema and semantic compatibility before execution.

## Interaction design
Start from template, visual builder or natural-language question. Display interpreted metric, period, grouping and filters; allow correction before saving. Preview data and chart; show loading, no data, partial data, stale data, invalid definition, timeout and permission-denied states. Distinguish zero from missing values. Provide keyboard navigation, accessible labels and table alternatives. Separate report author, viewer, publisher and dataset administrator permissions.

## Illustrative scenario
Manager asks “Show monthly inquiries, viewings and reservations by team.” Clarify event date versus creation date and reporting period. Select approved metrics and team dimension, validate access, calculate results, show chart and table, save definition if authorized. Avoid misleading conversion rates across different cohorts. Synthetic scenario only.

## Nonfunctional requirements
Define workload-specific latency and concurrency targets after baseline measurement; bound queries and exports; preserve tenant isolation, reproducibility, auditability, accessibility and version compatibility. Record acceptance tests for normal, ambiguous, unauthorized, empty, failed and cancelled requests.