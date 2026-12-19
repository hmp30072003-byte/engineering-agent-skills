# Open Agent Skills (agentskills.io) Cross-IDE Compatibility Linter

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Agent skills authored for one tool often break in Antigravity, Claude Code, or Codex due to malformed YAML frontmatter or missing script paths.

## Engineering Context
Validates SKILL.md frontmatter, kebab-case naming, relative resource links, secret hygiene, and executable dry-run behavior.

Key integrated APIs and concepts:
- `yaml`
- `pathlib`
- `ast`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/cross-ide-skill-validator/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/lint_agent_skill.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (yaml, pathlib)"]
    M --> O["Structured Artifacts (skill_lint_report.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/cross-ide-skill-validator` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/cross-ide-skill-validator ~/.gemini/antigravity/skills/cross-ide-skill-validator
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/cross-ide-skill-validator .claude/skills/cross-ide-skill-validator
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/cross-ide-skill-validator ~/.codex/skills/cross-ide-skill-validator
```

## Usage Example

```bash
python .agents/skills/cross-ide-skill-validator/scripts/lint_agent_skill.py --input .agents/skills/cross-ide-skill-validator/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/cross-ide-skill-validator/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/cross-ide-skill-validator/scripts/lint_agent_skill.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/cross-ide-skill-validator/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/cross-ide-skill-validator/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
