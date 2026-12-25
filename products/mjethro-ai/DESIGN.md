# MJETHRO-AI — Product design

Status: proposed design baseline; implementation must be verified.

## Purpose
MJETHRO-AI is an independent, reusable intelligence platform, currently in development preview and not live in CASMIQ. JANE is a specialized real estate AI assistant in preview branches only; it is distinct from the engine. Any JANE or CASMIQ integration is proposed, not deployed.

## Personas
Application integrators, business users through agents. Establish role-specific permissions, tasks, frequency and accessibility needs through interviews.

## Domain concepts
Agent configuration, conversation, context, tool definition, invocation, approval, result.

## Primary experience
Request → intent → authorized context → tool proposal → validation → approval if required → execution → response.

## Interaction requirements
Expose current state, available actions, validation errors and outcomes. Preserve user control over consequential actions. Provide empty, loading, failure and permission-denied states. Support recovery without duplicate operations. Use accessible labels and keyboard navigation. Keep domain-specific configuration separate from reusable technology where practical.

## Acceptance scenarios
Document normal completion, ambiguous input, missing data, unauthorized action, cancellation, retry and audit review. For each scenario record actor, preconditions, input, expected result and observed result. Do not treat a conceptual scenario as evidence.

## Design decisions to resolve
Confirm user roles, scope of self-service, configuration ownership, terminology, integration boundaries and prototype evidence. Record alternatives and rationale before committing implementation decisions.
