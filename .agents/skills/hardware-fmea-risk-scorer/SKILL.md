---
name: hardware-fmea-risk-scorer
description: "Automated DFMEA / PFMEA RPN & Action-Priority Scorer. Use when the user asks to automate automated dfmea / pfmea rpn & action-priority scorer, run cross ide agents workflows (csv, json), or generate validated engineering outputs (fmea_priority_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Automated DFMEA / PFMEA RPN & Action-Priority Scorer

## Purpose
Tracking Severity, Occurrence, and Detection rankings across hardware subsystems in ad-hoc spreadsheets obscures high-AP failure modes.

## Engineering Context
Evaluates AIAG-VDA Action Priority (High/Medium/Low) and RPN rankings, linking mitigations to verification test IDs.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `score_dfmea_risks.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/score_dfmea_risks.py`

| Flag | Description |
| --- | --- |
| `--fmea-csv` | CLI parameter for `score_dfmea_risks.py` |
| `--rpn-threshold` | CLI parameter for `score_dfmea_risks.py` |
| `--dry-run` | CLI parameter for `score_dfmea_risks.py` |
| `--output` | CLI parameter for `score_dfmea_risks.py` |

Example invocation:
```bash
python .agents/skills/hardware-fmea-risk-scorer/scripts/score_dfmea_risks.py --input .agents/skills/hardware-fmea-risk-scorer/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `fmea_priority_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
