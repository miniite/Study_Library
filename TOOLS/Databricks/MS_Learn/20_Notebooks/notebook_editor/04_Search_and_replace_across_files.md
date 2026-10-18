---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/04_Search_and_replace_across_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Search and replace across files

[← Find and replace text](<03_Find_and_replace_text.md>) · [Change shortcut for multicursor and column selection →](<05_Change_shortcut_for_multicursor_an.md>) · section 4/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Search** pane to find and replace text across the files in a Azure Databricks Git folder or Declarative Automation Bundles project. The search scope is the root of the current Git folder or project.

![The Search pane shows matching text and replacement previews across files.](<../../_media/multi_file_search_replace_6f0f0f_e297fe.png>)

By default, a search displays up to 100 matching lines per file, 500 files, and 5,000 matches, and times out after 180 seconds. The **Search** pane indicates when results are truncated.

To search and replace across files:

1. Open a file in a [Git folder](<../../23_Developers/repos.md>) or a [Declarative Automation Bundles project](<../../23_Developers/workspace_author/_index.md>).
2. Connect to either an all-purpose compute resource running Databricks Runtime 18.1 or later, or serverless compute environment version 5 or later. SQL warehouses are not supported.
3. Click ![Search icon.](<../../_media/searchicon_6d3c17_914709.svg>) in the left sidebar.
4. Enter a search term. Results are grouped by file.
5. Optionally, select **Match case**, **Match whole word**, or **Use regular expression**. If none are selected, Azure Databricks performs a case-insensitive literal search that can match part of a word.
6. To restrict the search by path or file type, click **Show file filters** and enter comma-separated glob patterns in **files to include** or **files to exclude**. For example, include `*.py, src/**` or exclude `*.ipynb`.
7. Click a result to open the file at the matching location.
8. Click **Toggle replace** and enter the replacement text.
9. Optionally, select **Preserve case** to adapt the replacement to common capitalization patterns in each match.
10. Replace one match, all matches in one file, or all matches in the current results. You can dismiss a match or file to exclude it without changing the source file.
11. Review and confirm the operation when you select **Replace all**. **Replace all** applies only to matches in the current results. If the results are truncated, hidden matches are not replaced. Refine the search or use file filters to narrow the results before replacing text.

When the search input is selected, use the up and down arrow keys to cycle through previous search terms.

Replacement text is inserted literally. Regular expression capture groups and escape sequences in the replacement text are not expanded.

Before writing each file, Azure Databricks verifies that every matched line is unchanged from the search. If any matched line changed, Azure Databricks skips the entire file. Azure Databricks also skips a previously valid `.ipynb` notebook if the replacement would make its JSON unparsable.

## Variable inspection

To display information about a variable defined in a SQL or Python notebook, hover your cursor over the variable name. Python variable inspection requires Databricks Runtime 12.2 LTS or above.

![how to inspect a variable](<../../_media/variable_inspection_8bfd92_16afeb.png>)

See [Variable explorer](<../debugger.md#variable-explorer>).

## Go to definition

When a Python notebook is attached to a compute resource, you can quickly go to the definition of a variable, function, system module, or the code behind a `%run` statement.

To do this, hold down the **Cmd** key on macOS or the **Ctrl** key on Windows and hover over the variable, function name, or system module. If a definition is found, the name turns into a hyperlink. Click on the link to jump to its definition, which may open in a new tab. You can also right-click, and then click **Go to definition** or **Peek definition**.



The “go to definition” feature is available in Databricks Runtime 12.2 LTS and above and serverless environment 1 and above.

## Code folding

Code folding lets you temporarily hide sections of code. This can be helpful when working with long code blocks because it lets you focus on specific sections of code you are working on.

To hide code, place your cursor at the far left of a cell. Downward-pointing arrows appear at logical points where you can hide a section of code. Click the arrow to hide a code section. Click the arrow again (now pointing to the right) to show the code.

![how to fold code](<../../_media/code_folding_b05509_142496.gif>)

For more details, including keyboard shortcuts, see the [VS Code documentation](https://code.visualstudio.com/docs/editor/codebasics#_folding).

## Multicursor support

You can create multiple cursors to make simultaneous edits easier, as shown in the video:

![how to use multiple cursors](<../../_media/multi_cursor_1a79f7_4a62ea.gif>)

To create multiple cursors in a cell:

- On macOS, hold down the `Option` key and click in each location to add a cursor.
- On Windows, hold down the `Alt` key and click in each location to add a cursor.
- You also have the option to change the shortcut. See [Change shortcut for multicursor and column selection](#key-modifier-for-editor).

On macOS, you can create multiple vertically aligned cursors by using the keyboard shortcut `Option`+`Command`+ up or down arrow key.

## Column (box) selection

To select multiple items in a column, click at the upper left of the area you want to capture. Then:

- On macOS, press `Shift` + `Option` and drag to the lower right to capture one or more columns.
- On Windows, press `Shift` + `Alt` and drag to the lower right to capture one or more columns.
- You also have the option to change the shortcut. See [Change shortcut for multicursor and column selection](#key-modifier-for-editor).

![how to select columns](<../../_media/select_columns_7af543_34bfd1.gif>)
