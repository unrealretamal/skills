# Phase 1: Capture findings

## Inputs

- The [audit log template](../templates/audit-log.md) and the current request.
- The repo rules and design docs, if you have the code.

## Process

1. Record the URL and revision under audit.
2. Open the home in a clean session at 390 and 1440 px.
3. Try to find the CV, understand the person's role, and reach every case study. Check each route and the size of touch targets (minimum 44 px).
4. Repeat with reduced motion enabled, and without the chat provider if the environment allows it.
5. Measure lab timings on three clean sessions. Record browser, viewport and network.
6. If the site has an AI assistant, ask the same question in independent sessions in English and one more language. Open the source of each answer. Check that it works with distinct decisions from different cases (`<CASE_A>` against `<CASE_B>`), shows links, and admits uncertainty when it has no data. If the query is guided or the provider is simulated, log it.

## Output and check

Fill the Findings section of the log. Each finding has a reproduction step, observed result and source. Mark unrunnable scenarios as pending.
