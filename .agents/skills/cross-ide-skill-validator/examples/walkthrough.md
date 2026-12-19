# Prompt Walkthrough: Open Agent Skills (agentskills.io) Cross-IDE Compatibility Linter

## Example User Prompt
> "Use `cross-ide-skill-validator` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `cross-ide-skill-validator` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/cross-ide-skill-validator/scripts/lint_agent_skill.py --input .agents/skills/cross-ide-skill-validator/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
