# Phase 3: Verify and close the log

## Inputs

- The log from this run.
- The repo verification gate (lint, typecheck, tests, build) and its end-to-end suites, if you have the code.

## Process

1. Run the gate and the suites that apply to the change, including the home flows at mobile and desktop.
2. Compare the assistant's scope answer with the real page and confirm the cited source opens. In a comparison between two cases, check both sources and that the next turn does not inherit a single selection.
3. Record environment, revision or PR, inspected route and concise evidence per result. For a production review add the deployed SHA when verifiable.
4. A simulated provider call checks the interface and provider contract only. Log a real-model evaluation and a physical Safari check separately.

## Output and check

Close every row with `pass`, `fail` or `pending` plus evidence. An agent that reads only the skill and the log must be able to repeat the walkthrough and know what is still open.
