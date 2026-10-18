---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/02_Cell_execution_minimap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Cell execution minimap

[← Edit mode and command mode](<01_Edit_mode_and_command_mode.md>) · [Find and replace text →](<03_Find_and_replace_text.md>) · section 2/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get a visual overview of your notebook’s execution status, use the cell execution minimap. The minimap appears in the right margin and shows a status bar for each executable cell.

Status bars indicate the following execution states:

- Light grey: Cell is static.
- Dark grey: Cell is either skipped or queued for execution.
- Light grey with moving bar: Cell is currently running.
- Green: Cell ran successfully without errors.
- Red: Cell failed with an error.

To interact with the minimap:

- Hover over the minimap to see a list of executable cells, their titles, and their execution states.
- Click an entry to jump directly to that cell in the notebook.
- Click **Go to last run cell** or **Go to first failed cell** to navigate to the most recently run or first failed cell.

The minimap helps you track execution progress at a glance and quickly navigate while debugging or developing.

![execution minimap](<../../_media/cell_execution_minimap_b87e35_de739f.png>)
