# CASMIQ user guide

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Audience** | Agents, managers, administrators, evaluators |
| **Document version** | 1.2 |
| **Revision date** | 31 December 2026 |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) |
| **Live demonstration** | [staging.casmiq.uk/demo](https://staging.casmiq.uk/demo) |

This guide describes the main workflows. It is a public summary. The in-app Page Guide and the guide published at `/guide` on the application remain the screen-level help. Use sample data only. Do not enter real customer records on a demonstration host.

## 1. See the product without an account

1. Open [https://casmiq.uk](https://casmiq.uk).
2. Choose **Explore the demo**.
3. On [https://staging.casmiq.uk/demo](https://staging.casmiq.uk/demo), pick a sample company and a person, or start a sandbox.

The public landing states that the demo needs no account, uses made-up companies, and is read-only. Free trials are announced as opening soon. Figures on the landing page are labelled sample data.

## 2. Sign in

Open the sign-in page of the installation you were given. Staging is [https://staging.casmiq.uk/login](https://staging.casmiq.uk/login). The application host [https://app.casmiq.uk/login](https://app.casmiq.uk/login) is a separate installation.

- Use the work email and password of that installation.
- Administrators use two-step sign-in.
- A first visit may use a setup link or a registration code from the company.
- A session ends after eight hours without activity.

Do not share passwords in chat or tickets.

## 3. Work the day as an agent

1. Open **My Day**. Late work is listed first.
2. Open **Leads**. Use attention reasons: no reply, overdue follow-up, or quiet for too long.
3. Open a lead. Record a call, meeting, message or email. Only recorded customer contact counts as a first response.
4. Create the next task before leaving the record.
5. If a viewing is needed, book it on the calendar and request transport if the company uses it.
6. When the sale advances, open or create the deal and move the stage.

On a phone, the same work uses the bottom bar. Nothing needs to be installed.

## 4. Take or hand over a lead

- An unassigned lead can sit in a pool. One claim wins.
- A handover is an offer. Responsibility moves when the other person accepts.
- Lateness does not silently change the owner.
- A manager or pool coordinator can assign a waiting pool lead.

## 5. Run property sales

| Step | Where |
|---|---|
| Keep the listing | Properties |
| Book the visit | Calendar and viewings |
| Arrange travel | Transport |
| Hold a unit or lot | Reservations, if the company switched holds on |
| Track the sale | Deals |

A property can show **On hold** while a reservation is open. One open hold per property is the rule described in the specification.

## 6. Ask for an internal decision

Open **Requests**. Choose the request type, attach the record, and send it to the named approvers. The requester does not approve their own request, except where a solo-owner policy allows a direct action.

## 7. Read the numbers

Managers open reporting, the team view, and **Report Studio** to build a saved report from authorized datasets. **My Reports** offers ready-made recipes. The prompt field on My Reports matches keywords. It is not an AI model.

Each figure is limited to the records the viewer may see.

## 8. Administer a company

An administrator uses Settings for company profile, people, teams, modules, lead routing, Meta Lead Ads, document storage, automation rules, audit and legal details.

Connect Facebook only with the company’s own Pages. Never paste an App Secret into chat.

## 9. JANE, if it is switched on

JANE is the assistant for people who work in CASMIQ. It is not a customer-facing agent.

- It is off unless the installation enables it.
- A reply may point at a record. CASMIQ loads the record with the person’s own rights.
- A proposed change opens CASMIQ’s own form. The person saves it.
- A separate controlled preview of JANE exists at [https://jane.casmiq.uk](https://jane.casmiq.uk). That preview uses synthetic data and requires credentials issued for the preview. It is not a CASMIQ customer deployment.

## 10. What this guide does not claim

- No paying customer workflow has been observed.
- Live Facebook delivery is not treated as proven in this edition.
- Automated billing is not built.
- Workflow Studio is not part of CASMIQ.

Further specification: [02](02-DESIGN-AND-SPECIFICATIONS.md). Evidence: [06](06-READINESS-AND-VALIDATION.md).
