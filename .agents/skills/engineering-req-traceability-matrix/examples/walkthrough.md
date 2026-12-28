# Prompt Walkthrough: Systems Engineering Requirements Traceability Matrix (RTM) Verifier

## Example User Prompt
> "Use `engineering-req-traceability-matrix` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `engineering-req-traceability-matrix` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/engineering-req-traceability-matrix/scripts/verify_rtm_coverage.py --input .agents/skills/engineering-req-traceability-matrix/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
