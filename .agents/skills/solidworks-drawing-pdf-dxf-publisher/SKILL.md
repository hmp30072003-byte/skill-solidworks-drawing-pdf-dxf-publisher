---
name: solidworks-drawing-pdf-dxf-publisher
description: "SOLIDWORKS .SLDDRW Drawing Batch PDF & Sheet-Metal DXF Publisher. Use when the user asks to automate solidworks .slddrw drawing batch pdf & sheet-metal dxf publisher, run solidworks cad workflows (DrawingDoc, ExportToDWG2, ExportPdfData), or generate validated engineering outputs (release_package_manifest.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS .SLDDRW Drawing Batch PDF & Sheet-Metal DXF Publisher

## Purpose
Manufacturing release packages require synchronized PDF drawing prints and flat-pattern DXFs with bend lines verified.

## Engineering Context
Audits sheet-metal bend/flat-pattern status, generates release naming conventions, and validates drawing revision blocks.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `publish_drawings_dxf.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/publish_drawings_dxf.py`

| Flag | Description |
| --- | --- |
| `--drawing-list` | CLI parameter for `publish_drawings_dxf.py` |
| `--rev` | CLI parameter for `publish_drawings_dxf.py` |
| `--dry-run` | CLI parameter for `publish_drawings_dxf.py` |
| `--output` | CLI parameter for `publish_drawings_dxf.py` |

Example invocation:
```bash
python .agents/skills/solidworks-drawing-pdf-dxf-publisher/scripts/publish_drawings_dxf.py --input .agents/skills/solidworks-drawing-pdf-dxf-publisher/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `release_package_manifest.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
