# Prompt Walkthrough: Automated DFMEA / PFMEA RPN & Action-Priority Scorer

## Example User Prompt
> "Use `hardware-fmea-risk-scorer` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `hardware-fmea-risk-scorer` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/hardware-fmea-risk-scorer/scripts/score_dfmea_risks.py --input .agents/skills/hardware-fmea-risk-scorer/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
