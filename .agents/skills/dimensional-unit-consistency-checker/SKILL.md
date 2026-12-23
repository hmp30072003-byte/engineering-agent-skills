---
name: dimensional-unit-consistency-checker
description: "Engineering Script Dimensional-Unit & SI Conversion Consistency Checker. Use when the user asks to automate engineering script dimensional-unit & si conversion consistency checker, run cross ide agents workflows (json, unit-registry), or generate validated engineering outputs (unit_conversion_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Engineering Script Dimensional-Unit & SI Conversion Consistency Checker

## Purpose
Mixing mm vs m, RPM vs rad/s, and bar vs Pa across MATLAB, ANSYS, and Python glue scripts causes silent 1000x engineering errors.

## Engineering Context
Parses parameter dictionaries with explicit unit tags, applies Buckingham-Pi dimensional checks, and converts cleanly to canonical SI units.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `verify_engineering_units.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/verify_engineering_units.py`

| Flag | Description |
| --- | --- |
| `--params-json` | CLI parameter for `verify_engineering_units.py` |
| `--target-system` | CLI parameter for `verify_engineering_units.py` |
| `--dry-run` | CLI parameter for `verify_engineering_units.py` |
| `--output` | CLI parameter for `verify_engineering_units.py` |

Example invocation:
```bash
python .agents/skills/dimensional-unit-consistency-checker/scripts/verify_engineering_units.py --input .agents/skills/dimensional-unit-consistency-checker/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `unit_conversion_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
