---
id: "TOOLS/Databricks/MS_Learn/11_Genie/code_assistant/03_Get_help_with_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get coding help from Genie Code - Get help with code

[← Genie Code command shortcuts for notebooks](<02_Genie_Code_command_shortcuts_for_n.md>) · [overview ↑](<_index.md>) · section 3/3 of [Get coding help from Genie Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use Genie Code in Databricks notebooks to generate, explain, optimize, and debug Python and SQL code from natural-language prompts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant](https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code helps with code, both SQL and Python:

- Multi-step edits across cells and files from a single prompt. See [Use Genie Code for data science](<../ds_agent.md>).
- AI-based autocomplete in Databricks notebooks, the SQL editor, and the file editor.
- Data filtering with natural-language prompts.
- Code debugging with **Diagnose Error**.

### Get inline code suggestions: Python and SQL examples

As you type, suggestions automatically appear. Press `Tab` to accept a suggestion. To manually trigger a suggestion, press `Option+Shift+Space` (on macOS) or `Control+Shift+Space` (on Windows).

![Animated GIF of code completion for SQL.](<../../_media/code_complete_sql_8140fd_b501db.gif>)

![Animated GIF of code completion for Python.](<../../_media/code_complete_python_e68b20_b2b804.gif>)

AI-based autocomplete can also generate code from comments:



### Filter data with natural language prompts

Use Genie Code to filter data outputs with natural language prompts.

To filter outputs with natural language, click the Filter icon in the output table and enter a prompt. For example, as in the animated example following, you can prompt “Show me only males in the USA.”



### Quick Fix

When code returns errors, Quick Fix automatically recommends fixes for basic errors that can be fixed in a single-line change.

Click **Accept and run** to make the recommended fix and continue running your code, as shown in the following screenshot:

![Screenshot of Genie Code inline bug fix UI.](<../../_media/assistant_quick_fix_65083e_357b2b.png>)

### Debug code: Python and SQL examples

To use Genie Code to fix code, do any of the following:

- Ask a question in the Genie Code pane.
- Click the **Diagnose Error** button that appears in the cell results when an error occurs.
- Click **Debug** to interactively step through the code line-by-line, set breakpoints, inspect variables, and analyze a program's execution.

The tabs below show **Diagnose error** examples in Python and SQL code:

#### Python

![Genie Code debugging example in Python.](<../../_media/diagnose_error_6e72d8_db90b7.png>)

#### SQL

![Genie Code debugging example in SQL.](<../../_media/diagnose_error_sql_a94876_a562f8.png>)

When you click **Diagnose error**, Genie Code automatically runs `/fix`.

### Debug environment errors

Genie Code can help diagnose and suggest fixes for environment failures, including library installation errors.

When there is an installation failure in the environment side panel, the Genie Code icon ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) appears in the bottom right. Click ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) to open the Genie Code pane, where Genie Code runs `/repairEnvironment` to help diagnose and fix the issue.

You can also open the pip logs and then click **Diagnose error** to run the `/repairEnvironment` command in the Genie Code pane.

For environment and GPU troubleshooting in notebooks connected to AI Runtime, see [Use Genie Code with AI Runtime](<../genie_code_d60cf5.md>).

### Optimize Python, PySpark, and SQL code

Using the slash prompt `/optimize`, evaluate and optimize Python, PySpark, and SQL code.

1. In a notebook cell or the SQL editor, click the ![Genie code color icon.](<../../_media/sparklecoloricon_f8d86f_2c2b51.svg>) Genie Code icon.
2. In the prompt box, type `/optimize`, and click the **Generate** button.
3. To use the optimization suggestions from Genie Code, click **Accept**.



Here's how `/optimize` helps with code:

- **Pre-run warnings:** Yellow underlines highlight opportunities to optimize your query before execution, such as when you are not filtering on a partition column. Hover over the underlined text to view optimization suggestions.
- **Post-run analysis:** After you run the code, click the **Optimize** button.
- **Table-level suggestions:** For example, when users create a table, they receive a hint recommending `CREATE TABLE CLUSTER BY AUTO`.

## Additional resources

The following articles contain additional information about using Genie Code:

- [Genie Code](<../genie_code.md>)
- [Genie Code features and capabilities](<../features_capabilities.md>)
- [Databricks AI assistive features trust and safety](<../databricks_ai_trust/_index.md>)
- [Measure Genie Code impact](<../impact.md>)
