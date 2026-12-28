---
name: engineering-req-traceability-matrix
description: "Systems Engineering Requirements Traceability Matrix (RTM) Verifier. Use when the user asks to automate systems engineering requirements traceability matrix (rtm) verifier, run cross ide agents workflows (json, csv), or generate validated engineering outputs (rtm_coverage_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Systems Engineering Requirements Traceability Matrix (RTM) Verifier

## Purpose
Linking system requirements (SYS-xxx) to simulation test cases and CAD revisions manually breaks ISO/ASPICE auditability.

## Engineering Context
Maps requirements against test evidence JSONs, flags orphan requirements or unverified claims, and computes coverage percentages.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `verify_rtm_coverage.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/verify_rtm_coverage.py`

| Flag | Description |
| --- | --- |
| `--reqs` | CLI parameter for `verify_rtm_coverage.py` |
| `--evidence` | CLI parameter for `verify_rtm_coverage.py` |
| `--dry-run` | CLI parameter for `verify_rtm_coverage.py` |
| `--output` | CLI parameter for `verify_rtm_coverage.py` |

Example invocation:
```bash
python .agents/skills/engineering-req-traceability-matrix/scripts/verify_rtm_coverage.py --input .agents/skills/engineering-req-traceability-matrix/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `rtm_coverage_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
