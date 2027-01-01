# Automated DFMEA / PFMEA RPN & Action-Priority Scorer

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Tracking Severity, Occurrence, and Detection rankings across hardware subsystems in ad-hoc spreadsheets obscures high-AP failure modes.

## Engineering Context
Evaluates AIAG-VDA Action Priority (High/Medium/Low) and RPN rankings, linking mitigations to verification test IDs.

Key integrated APIs and concepts:
- `csv`
- `json`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/hardware-fmea-risk-scorer/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/score_dfmea_risks.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (csv, json)"]
    M --> O["Structured Artifacts (fmea_priority_report.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/hardware-fmea-risk-scorer` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/hardware-fmea-risk-scorer ~/.gemini/antigravity/skills/hardware-fmea-risk-scorer
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/hardware-fmea-risk-scorer .claude/skills/hardware-fmea-risk-scorer
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/hardware-fmea-risk-scorer ~/.codex/skills/hardware-fmea-risk-scorer
```

## Usage Example

```bash
python .agents/skills/hardware-fmea-risk-scorer/scripts/score_dfmea_risks.py --input .agents/skills/hardware-fmea-risk-scorer/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/hardware-fmea-risk-scorer/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/hardware-fmea-risk-scorer/scripts/score_dfmea_risks.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/hardware-fmea-risk-scorer/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/hardware-fmea-risk-scorer/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
