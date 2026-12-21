---
name: audit-portfolio
description: Repeatable audit of a live designer or design-engineer portfolio from two seats, hiring manager and QA. Captures evidence, fixes confirmed findings by priority when asked, and records the result. Use when auditing, re-auditing or QA-ing a portfolio site, its case studies, CV access, metrics and any on-site AI assistant.
---

# Audit Portfolio

Run the audit the way a hiring manager scans the site, then the way QA would break it. The log is the product of each session: the skill keeps the contracts, the log carries state and evidence.

Replace `<SITE_URL>` with the site under audit and `<CASE_A>`, `<CASE_B>` with real case studies on it.

## Phases

1. [Capture the evidence](phases/01-capture.md).
2. [Fix confirmed findings](phases/02-fix.md), only when the request includes changes.
3. [Verify and close the log](phases/03-verify.md).

Start a new session from the [audit log template](templates/audit-log.md). All three phases write to the same log.

## Rules

- Never invent a finding. Each one carries reproduction steps, observed result and source.
- Mark any scenario you could not run as `pending`. Do not skip it silently.
- Every metric on the site is attributed to a source and a scope (period, denominator, method) or flagged.
- Keep what already works: hero, intro and public links stay unless the finding is about them.

Method adapted from [ICM Architect](https://github.com/RinDig/icm-architect).
