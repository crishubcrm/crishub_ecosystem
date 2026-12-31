# CASMIQ feature reference

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Document version** | 1.2 |
| **Revision date** | 31 December 2026 |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) |
| **Authoritative specification** | [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) |

This page is the short feature map. Capability identifiers, rules and acceptance criteria stay in document 02. Status words are the same as in document 02. **Implemented** means the function is on `main` with automated tests. It does not mean a paying customer uses it.

## Sales operations

| Feature | What a user does | Status |
|---|---|---|
| Contacts and companies | Keep one customer history; merge only by a person | Implemented |
| Lead capture | Form, import, connector, Meta Lead Ads, or by hand | Implemented. Live Meta delivery still requires verification |
| Attention and first response | See why a lead needs work; only recorded customer contact counts | Implemented |
| Ownership, pools, claims, handovers | One holder; a claim wins once; handover moves on acceptance | Implemented |
| Lead routing | Rules choose the first owner of a new lead | Implemented |
| Project attribution | Map a Page, form, ad or marked answer to a project | Implemented on `main` after the self-service merge. Live provider identifiers still depend on Meta verification |
| Activities, tasks, calendar | Log work, follow up, see the week | Implemented |
| Messaging channels | Messenger and WhatsApp intake | Requires verification. Replies stay off by default |
| Deals and pipeline | Stages, board, stalled deals | Implemented |
| Forecast and goals | Optional forecast | Implemented, optional |

## Real estate

| Feature | Status |
|---|---|
| Property records | Implemented. No separate project entity; a free-text development field exists |
| Viewings (trippings) | Implemented |
| Transport for viewings | Implemented |
| Reservations (holds) | Implemented, optional per installation |
| Interest in a property | Implemented |
| Intelligent matching | Conceptual. No scoring code was found |

## Operations, reporting, platform

| Feature | Status |
|---|---|
| Requests and approvals | Implemented |
| Built-in automation rules | Implemented. Not Workflow Studio |
| In-app Report Studio | Implemented |
| My Reports / Reports Assistant | Implemented. Prompt matching is keywords, not a language model |
| Documents and templates | Implemented |
| Import, export, saved views | Implemented |
| Roles, workspaces, audit, privacy tools | Implemented |
| Public demonstration and self-service access | Implemented on `main`. Public landing says free trials open soon |
| JANE conversation interface | Prototype when replies are scripted; live broker is on `main` and off by default |
| JANE live connection | Requires verification against the real assistant runtime on a deployed CASMIQ |
| Workflow Studio integration | Planned |
| Separate Report Studio product | Planned. Distinct from the in-app module |

## Related reading

- [User guide](USER-GUIDE.md)
- [Readiness and validation](06-READINESS-AND-VALIDATION.md)
- [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md)
