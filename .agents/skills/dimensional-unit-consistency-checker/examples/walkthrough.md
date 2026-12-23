# Prompt Walkthrough: Engineering Script Dimensional-Unit & SI Conversion Consistency Checker

## Example User Prompt
> "Use `dimensional-unit-consistency-checker` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `dimensional-unit-consistency-checker` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/dimensional-unit-consistency-checker/scripts/verify_engineering_units.py --input .agents/skills/dimensional-unit-consistency-checker/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
