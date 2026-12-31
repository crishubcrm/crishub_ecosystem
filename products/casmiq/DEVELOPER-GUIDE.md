# CASMIQ developer onboarding

| | |
|---|---|
| **Product** | CASMIQ |
| **Audience** | Engineers with authorized access to the private source repository |
| **Document version** | 1.2 |
| **Revision date** | 31 December 2026 |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) |

The source repository is private. This page does not grant access. It describes the public-safe shape of the work. Exact environment values, host names and secrets stay in authorized runbooks.

## What you are joining

CASMIQ is a modular monolith:

- Server: PHP 8.2 or later, Laravel 12, in the application tree of the private repository
- Browser: React 18, TypeScript, Vite, CrisGen UI
- API: versioned JSON under `/api/v1`, described by a generated OpenAPI contract
- Database: MySQL family. Staging uses MariaDB. Tests use disposable databases
- Deployment model: one installation and one database for each customer company, with organization-aware code

GitHub is used as a Git remote. The product repository does not use GitHub Actions as its CI system. Tests are run in an authorized environment.

## First local run

Authorized developers follow the private handbook. The public sequence is:

1. Install PHP 8.2+, Composer, Node.js, and Docker if you will run server-engine tests.
2. Install backend and frontend dependencies from the lock files.
3. Validate module manifests.
4. Migrate only a database you are allowed to change.
5. Seed synthetic demonstration data on a non-production installation.
6. Run the browser application. The default local adapter can use sample data; live mode calls `/api/v1`.

A fresh installation can also be set up in the browser. An installer tool can describe, inspect and plan an installation. In the version read for this edition, the installer plans and inspects; it does not change a server by itself.

## Rules that shape every change

- The server decides. The browser presents.
- Every query, job, export and report needs an organization context and fails closed without it.
- A business change, its audit entry and its event are written together. Side effects run after commit.
- New domain behaviour starts with a test.
- Tests never use a persistent customer database.
- No secret, dump or real customer data belongs in Git.

## Where contracts live

| Contract | Role |
|---|---|
| OpenAPI | HTTP operations of `/api/v1` |
| Event schemas | Published domain events |
| Capability catalog | Business capabilities mapped to operations |
| Assistant contract | What JANE or another runtime may send and read |

On `main` `ff5b3f40` this edition counted 60 module manifests, 737 OpenAPI operations, 86 event schemas and 715 capability-catalog entries. The generated catalog report in the source tree still carried an older source-version line; the counts above were taken from the files on `ff5b3f40`.

## Tests

| Suite | Role |
|---|---|
| Backend PHPUnit | Unit, integration, feature, regression; concurrency and volume on server engines |
| Vitest | Browser application unit and screen tests |
| Playwright | Browser journeys, usually against a simulated server |
| Deploy and installer tests | Scripts with stubs, plus optional Docker drills |

SQLite is the fast loop. It is not MySQL verification. A module is not called verified on MySQL until its listed tests pass on that engine.

## What not to do from this public page

Do not copy configuration names or values from private files into public documents. Do not point tests at staging or at any persistent host. Do not enable live customer messaging or paid provider calls from a documentation environment.

Architecture: [03](03-ARCHITECTURE-AND-TECHNOLOGY.md). Deployment overview: [DEPLOYMENT.md](DEPLOYMENT.md).
