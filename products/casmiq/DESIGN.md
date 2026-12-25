# CASMIQ — Product design

Status: proposed design baseline; implementation must be verified.

## Purpose
Industry-facing business operations application; real estate first.

## Personas
Agents, managers, administrators. Establish role-specific permissions, tasks, frequency and accessibility needs through interviews.

## Domain concepts
Customer inquiry, customer record, property, viewing, follow-up, approval, team, report.

## Primary experience
Lead capture → assignment → engagement → viewing → deal progression → reporting.

## Interaction requirements
Expose current state, available actions, validation errors and outcomes. Preserve user control over consequential actions. Provide empty, loading, failure and permission-denied states. Support recovery without duplicate operations. Use accessible labels and keyboard navigation. Keep domain-specific configuration separate from reusable technology where practical.

## Acceptance scenarios
Document normal completion, ambiguous input, missing data, unauthorized action, cancellation, retry and audit review. For each scenario record actor, preconditions, input, expected result and observed result. Do not treat a conceptual scenario as evidence.

## Design decisions to resolve
Confirm user roles, scope of self-service, configuration ownership, terminology, integration boundaries and prototype evidence. Record alternatives and rationale before committing implementation decisions.
