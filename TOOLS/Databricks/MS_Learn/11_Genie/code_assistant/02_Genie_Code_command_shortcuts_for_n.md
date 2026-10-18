---
id: "TOOLS/Databricks/MS_Learn/11_Genie/code_assistant/02_Genie_Code_command_shortcuts_for_n"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get coding help from Genie Code - Genie Code command shortcuts for notebooks

[← What Genie Code does in notebooks](<01_What_Genie_Code_does_in_notebooks.md>) · [Get help with code →](<03_Get_help_with_code.md>) · section 2/3 of [Get coding help from Genie Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use Genie Code in Databricks notebooks to generate, explain, optimize, and debug Python and SQL code from natural-language prompts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant](https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a notebook, Genie Code is available in the Genie Code pane or inline in a code cell. You can also mention Genie Code in a notebook comment to get help in the comment thread. See [Code comments](<../../20_Notebooks/notebooks_collaborate.md#command-comments>).

To use Genie Code directly in a code cell, press `Cmd+I` on MacOS or `Ctrl+I` on Windows. A text box appears in the cell. You can enter a question or comment in English and then press `Enter` (not `Shift+Enter`, like you would to run a cell) to have Genie Code generate a response.

![Inline assistant helps you locate and add enrichment data.](<../../_media/inline_assistant_enrich_data_1d3602_17a102.png>)

### Use slash commands for prompts

Slash commands are a shortcut for creating common prompts.

| Prompt text | What Genie Code does |
| --- | --- |
| `/` | Displays common commands |
| `/doc` | Comments the code in a diff view |
| `/explain` | Provides an explanation of the code in a cell |
| `/fix` | Proposes a fix to any code errors in a diff view |
| `/findTables` | Searches for relevant tables based on Unity Catalog metadata. To find features or feature tables, mention “features” or “feature tables” in the query. See [Find features and feature tables using Genie Code](<../../15_Machine_learning/ui_uc.md#features>). |
| `/findQueries` | Searches for relevant queries based on Unity Catalog metadata. |
| `/optimize` | Suggests performance improvements for SQL queries. |
| `/prettify` | Formats SQL queries for readability. |

When you use `/fix` or `/doc`, in the diff window select **Accept** to accept the proposed changes or **Reject** to keep the original code. If you accept the proposed code, the code does not automatically run. You can review the code before running it. If the generated code is not what you wanted, try again by adding more details or information to your comment. See [Tips to improve Genie Code responses](<../tips.md>).

Get detailed explanations of code snippets. Use the `/explain` prompt and include terms like “be concise” or “explain code line-by-line” to request the level of detail that you want. You can also ask Genie Code to add comments to the code.

For code autocomplete, performance may be better using the Genie Code pane than in a notebook cell.

Genie Code closes automatically if you **Accept** or **Reject** the code it generated.

### Reference tables in prompts using `@`

To quickly reference tables in Genie Code prompts, use the `@` (at) symbol.

![Table reference in a Genie Code prompt using the @ symbol](<../../_media/at_table_in_assistant_prompt_7781ce_90908c.png>)
