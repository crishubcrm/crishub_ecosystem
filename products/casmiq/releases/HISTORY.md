# CASMIQ version history

| | |
|---|---|
| **Document version** | 1.2 |
| **Revision date** | 31 December 2026 |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) |
| **Tags** | None |

This history is derived from `main` after 25 December 2026. It is not a commercial release note. Dates are commit dates on `main`.

## Current revision

`ff5b3f40` — 29 December 2026 — merge of Meta work into `main`.

The 25 December documentation edition described `57b1a82`. That commit is an ancestor of the current revision. About 149 commits landed on `main` between 25 December and 29 December 2026.

## 25 December 2026 — assistant candidate and demonstration clock

- JANE interface with scripted replies merged.
- Live assistant broker and delegated read identity merged, off by default.
- Prefill of CASMIQ’s own task form from a JANE proposal.
- Demonstration-data generator corrected so a fixed sample date no longer failed the suite.
- Capability catalog and business-object registry added.

## 26 December 2026 — one line, public site, installer

- Self-service line merged: CASMIQ naming, public demonstration, sign-up path, solo installation model, page guides.
- Landing site prepared as its own public site at `casmiq.uk`.
- Installer page and commands to configure, inspect and plan an installation.
- Browser setup asks for the installation model, including solo.
- UAT merge and related frontend wording fixes.

## 27 December 2026 — Meta evaluation, sign-in, legal pages

- Staging Meta permission tests recorded. Live lead-webhook delivery was not proven in that record.
- Sign-in page redesigned, with company links and a role choice.
- Legal pages published as version 1.0 in source. Live legal APIs on 31 December 2026 still reported that counsel had not reviewed them.
- Agents can choose who receives a Page’s leads; managers can assign from a pool.
- Error messages gained a support reference.

## 29 December 2026 — Meta merge

- Further Meta connection work merged to `main`.

## What this history does not say

- It does not declare a production release.
- It does not claim Meta App Review approval.
- It does not claim that staging or `app.casmiq.uk` runs exactly `ff5b3f40`. The live revision of each host was not read from a signed-in build identifier in this edition.

[Back to releases](README.md)
