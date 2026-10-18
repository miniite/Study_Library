---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/05_Change_shortcut_for_multicursor_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Change shortcut for multicursor and column selection

[← Search and replace across files](<04_Search_and_replace_across_files.md>) · [Browse data →](<06_Browse_data.md>) · section 5/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An alternate shortcut is available for multicursor and column (box) selection. With the alternate selection, the shortcuts change as follows:

- To create multiple cursors in a cell:
  - On macOS, hold down the `Cmd` key and click in each location to add a cursor.
  - On Windows, hold down the `Ctrl` key and click in each location to add a cursor.
- To select multiple items in a column, click at the upper left of the area you want to capture. Then:
  - On macOS, press `Option` and drag to the lower right to capture one or more columns.
  - On Windows, press `Alt` and drag to the lower right to capture one or more columns.

To turn on the alternate shortcuts, do the following:

1. Click your username at the upper-right of the workspace, then click **Settings** in the drop-down list.
2. In the **Settings** sidebar, select **Developer**.
3. In the **Code editor** section, change the **Key modifier for multi-cursor click** setting to **Cmd** for macOS or **Ctrl** for Windows.

When you turn on alternate shortcuts, the keyboard shortcut for creating multiple vertically aligned cursors doesn't change.
