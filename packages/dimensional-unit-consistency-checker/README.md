# Engineering Script Dimensional-Unit & SI Conversion Consistency Checker

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Mixing mm vs m, RPM vs rad/s, and bar vs Pa across MATLAB, ANSYS, and Python glue scripts causes silent 1000x engineering errors.

## Engineering Context
Parses parameter dictionaries with explicit unit tags, applies Buckingham-Pi dimensional checks, and converts cleanly to canonical SI units.

Key integrated APIs and concepts:
- `json`
- `unit-registry`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/dimensional-unit-consistency-checker/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/verify_engineering_units.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (json, unit-registry)"]
    M --> O["Structured Artifacts (unit_conversion_report.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/dimensional-unit-consistency-checker` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/dimensional-unit-consistency-checker ~/.gemini/antigravity/skills/dimensional-unit-consistency-checker
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/dimensional-unit-consistency-checker .claude/skills/dimensional-unit-consistency-checker
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/dimensional-unit-consistency-checker ~/.codex/skills/dimensional-unit-consistency-checker
```

## Usage Example

```bash
python .agents/skills/dimensional-unit-consistency-checker/scripts/verify_engineering_units.py --input .agents/skills/dimensional-unit-consistency-checker/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/dimensional-unit-consistency-checker/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/dimensional-unit-consistency-checker/scripts/verify_engineering_units.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/dimensional-unit-consistency-checker/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/dimensional-unit-consistency-checker/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
