# SOLIDWORKS .SLDDRW Drawing Batch PDF & Sheet-Metal DXF Publisher

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Manufacturing release packages require synchronized PDF drawing prints and flat-pattern DXFs with bend lines verified.

## Engineering Context
Audits sheet-metal bend/flat-pattern status, generates release naming conventions, and validates drawing revision blocks.

Key integrated APIs and concepts:
- `DrawingDoc`
- `ExportToDWG2`
- `ExportPdfData`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-drawing-pdf-dxf-publisher/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/publish_drawings_dxf.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (DrawingDoc, ExportToDWG2)"]
    M --> O["Structured Artifacts (release_package_manifest.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-drawing-pdf-dxf-publisher` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-drawing-pdf-dxf-publisher ~/.gemini/antigravity/skills/solidworks-drawing-pdf-dxf-publisher
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-drawing-pdf-dxf-publisher .claude/skills/solidworks-drawing-pdf-dxf-publisher
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-drawing-pdf-dxf-publisher ~/.codex/skills/solidworks-drawing-pdf-dxf-publisher
```

## Usage Example

```bash
python .agents/skills/solidworks-drawing-pdf-dxf-publisher/scripts/publish_drawings_dxf.py --input .agents/skills/solidworks-drawing-pdf-dxf-publisher/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-drawing-pdf-dxf-publisher/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-drawing-pdf-dxf-publisher/scripts/publish_drawings_dxf.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-drawing-pdf-dxf-publisher/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-drawing-pdf-dxf-publisher/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
