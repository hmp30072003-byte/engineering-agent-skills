---
name: multi-agent-design-review-gate
description: "Multi-Agent Hardware Design-Review Orchestrator (EM / Thermal / DFM). Use when the user asks to automate multi-agent hardware design-review orchestrator (em / thermal / dfm), run cross ide agents workflows (json, workflow-orchestrator), or generate validated engineering outputs (design_review_verdict.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Multi-Agent Hardware Design-Review Orchestrator (EM / Thermal / DFM)

## Purpose
Single-discipline optimization causes blind spots where electromagnetic gains violate thermal limits or CNC manufacturability.

## Engineering Context
Coordinates domain reviewer checks (EM, thermal, mechanical/DFM), resolves cross-domain constraint conflicts, and computes a Pareto readiness score.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `run_design_review_gate.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/run_design_review_gate.py`

| Flag | Description |
| --- | --- |
| `--design-bundle` | CLI parameter for `run_design_review_gate.py` |
| `--dry-run` | CLI parameter for `run_design_review_gate.py` |
| `--output` | CLI parameter for `run_design_review_gate.py` |

Example invocation:
```bash
python .agents/skills/multi-agent-design-review-gate/scripts/run_design_review_gate.py --input .agents/skills/multi-agent-design-review-gate/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `design_review_verdict.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
