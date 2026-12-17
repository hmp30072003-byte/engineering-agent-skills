# Prompt Walkthrough: Multi-Agent Hardware Design-Review Orchestrator (EM / Thermal / DFM)

## Example User Prompt
> "Use `multi-agent-design-review-gate` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `multi-agent-design-review-gate` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/multi-agent-design-review-gate/scripts/run_design_review_gate.py --input .agents/skills/multi-agent-design-review-gate/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
