---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/07_Personalized_autocomplete"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Personalized autocomplete

[← Browse data](<06_Browse_data.md>) · [Python error highlighting →](<08_Python_error_highlighting.md>) · section 7/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Autocomplete automatically completes code segments as you type them. Completable objects include types, classes, and objects, as well as SQL database, table names, structs, maps, arrays, and [query snippets](<../../09_Data_warehousing/query_snippets.md>). When referencing common table expressions (CTEs) that use `SELECT *`, autocomplete provides column recommendations based on the underlying table structure. Databricks uses your Unity Catalog metadata and usage to personalize suggestions.

- For Python cells, the notebook must be [attached to a compute resource](<../notebook_compute.md#attach>) for autocomplete to work, and you must [run all cells](<../run_notebook.md>) that define completable objects.
- For SQL cells, autocomplete suggests keywords and basic syntax even if the notebook isn't attached to any compute resource.
  - If the workspace is enabled for Unity Catalog, autocomplete also suggests catalog, schema, table, and column names for tables in Unity Catalog.
  - If the workspace isn't enabled for Unity Catalog, the notebook must be attached to an all-purpose compute resource or a [SQL warehouse](<../../18_Compute/sql_warehouse.md>) to suggest table or column names.

Autocomplete suggestions automatically appear when you type in a cell. Use the up and down arrow keys or your mouse to select a suggestion, and press **Tab** or **Enter** to insert the selection into the cell.

Note

Server autocomplete in R notebooks is blocked during command execution.

Autocomplete is enabled by default but can be disabled in your [user settings](<../notebooks_manage.md#configure-notebook-settings>):

- To turn off autocomplete suggestions, toggle **Autocomplete as you type**. When autocomplete is off, you can display autocomplete suggestions by pressing **Ctrl + Space**.
- To prevent **Enter** from inserting autocomplete suggestions, toggle **Enter key accepts autocomplete suggestions**.

## Bracket matching

When you click near a parenthesis, square bracket, or curly brace, the editor highlights that character and its matching bracket.

![show the corresponding bracket](<../../_media/bracket_matching_aada5c_e14a37.png>)
