---
name: cross-ide-skill-validator
description: "Open Agent Skills (agentskills.io) Cross-IDE Compatibility Linter. Use when the user asks to automate open agent skills (agentskills.io) cross-ide compatibility linter, run cross ide agents workflows (yaml, pathlib, ast), or generate validated engineering outputs (skill_lint_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Open Agent Skills (agentskills.io) Cross-IDE Compatibility Linter

## Purpose
Agent skills authored for one tool often break in Antigravity, Claude Code, or Codex due to malformed YAML frontmatter or missing script paths.

## Engineering Context
Validates SKILL.md frontmatter, kebab-case naming, relative resource links, secret hygiene, and executable dry-run behavior.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `lint_agent_skill.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/lint_agent_skill.py`

| Flag | Description |
| --- | --- |
| `--skill-dir` | CLI parameter for `lint_agent_skill.py` |
| `--strict` | CLI parameter for `lint_agent_skill.py` |
| `--dry-run` | CLI parameter for `lint_agent_skill.py` |
| `--output` | CLI parameter for `lint_agent_skill.py` |

Example invocation:
```bash
python .agents/skills/cross-ide-skill-validator/scripts/lint_agent_skill.py --input .agents/skills/cross-ide-skill-validator/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `skill_lint_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
