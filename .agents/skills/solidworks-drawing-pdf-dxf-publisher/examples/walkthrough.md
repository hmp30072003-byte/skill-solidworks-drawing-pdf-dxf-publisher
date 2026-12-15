# Prompt Walkthrough: SOLIDWORKS .SLDDRW Drawing Batch PDF & Sheet-Metal DXF Publisher

## Example User Prompt
> "Use `solidworks-drawing-pdf-dxf-publisher` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-drawing-pdf-dxf-publisher` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-drawing-pdf-dxf-publisher/scripts/publish_drawings_dxf.py --input .agents/skills/solidworks-drawing-pdf-dxf-publisher/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
