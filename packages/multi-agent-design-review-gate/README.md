# Multi-Agent Hardware Design-Review Orchestrator (EM / Thermal / DFM)

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Single-discipline optimization causes blind spots where electromagnetic gains violate thermal limits or CNC manufacturability.

## Engineering Context
Coordinates domain reviewer checks (EM, thermal, mechanical/DFM), resolves cross-domain constraint conflicts, and computes a Pareto readiness score.

Key integrated APIs and concepts:
- `json`
- `workflow-orchestrator`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/multi-agent-design-review-gate/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/run_design_review_gate.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (json, workflow-orchestrator)"]
    M --> O["Structured Artifacts (design_review_verdict.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/multi-agent-design-review-gate` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/multi-agent-design-review-gate ~/.gemini/antigravity/skills/multi-agent-design-review-gate
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/multi-agent-design-review-gate .claude/skills/multi-agent-design-review-gate
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/multi-agent-design-review-gate ~/.codex/skills/multi-agent-design-review-gate
```

## Usage Example

```bash
python .agents/skills/multi-agent-design-review-gate/scripts/run_design_review_gate.py --input .agents/skills/multi-agent-design-review-gate/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/multi-agent-design-review-gate/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/multi-agent-design-review-gate/scripts/run_design_review_gate.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/multi-agent-design-review-gate/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/multi-agent-design-review-gate/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
