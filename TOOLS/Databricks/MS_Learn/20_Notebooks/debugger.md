---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/debugger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/debugger"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/debugger)

<!-- explainer:start -->
> **From Microsoft Learn** - Debug Python notebooks in Databricks with the interactive debugger: set breakpoints, step through code, inspect variables, and use the debug console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/debugger](https://learn.microsoft.com/en-us/azure/databricks/notebooks/debugger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks notebooks include a built-in interactive debugger, available for Python code only.

The interactive debugger provides breakpoints, step-by-step execution, variable inspection, and more tools to help you develop code in notebooks more efficiently.

## Requirements

To access the debugger, your notebook must be connected to one of the following compute resources:

- [Serverless compute](<../18_Compute/notebooks.md>)
- Compute with [access mode](<../18_Compute/configure/_index.md>) set to **Standard** (formerly shared) in Databricks Runtime 14.3 LTS and above
- Compute with [access mode](<../18_Compute/configure/_index.md>) set to **Dedicated** (formerly single user) in Databricks Runtime 13.3 LTS and above
- Compute with [access mode](<../18_Compute/configure/_index.md>) set to **No Isolation Shared** in Databricks Runtime 13.3 LTS and above

### Enable the debugger

Use the following steps to enable the debugger:

1. Click your username at the upper-right of the workspace and select **Settings** from the drop-down list.
2. In the **Settings** sidebar, select **Developer**.
3. In the **Editor settings** section, turn on **Python Notebook Interactive Debugger**.

## Start debugging

To start the debugger, follow these steps:

1. Add one or more breakpoints by clicking in the gutter of a cell. To remove a breakpoint, click on it again.

   ![create and remove breakpoints video](<../_media/breakpoints_2bdae1_af8ad7.gif>)
2. Start the debugging session by using one of the following options:

   - Click **Run > Debug cell**.
   - Use the keyboard shortcut **Option + Shift + D**.
   - From the cell run menu, select **Debug cell**.

   ![debug cell item in cell run menu](<../_media/debug_in_cell_menu_a6a7e7_ebd786.png>)

A debug session starts automatically and runs the selected cell.

You can also start the debugger if a cell triggers an error. At the bottom of the cell output, click ![Debug button](<../_media/debug_button_656707_cf3695.png>).

When a debug session is active, the debug toolbar ![Debug toolbar](<../_media/debug_toolbar_03d11c_b5fd0a.png>) appears at the top of the cell.

## Debugging actions

![annotated debugger toolbar](<../_media/debugger_toolbar_17464d_e5460d.png>)

In a debug session, you can do the following:

- Set or remove breakpoints.
- View the values of variables at a breakpoint.
- Step through the code.
- Step into or out of a function.
- Locate the line the debugger is stopped at.

When the code reaches a breakpoint, it stops before the line is run, not after.

Use the buttons in the debugger toolbar to step through the code. As you step through the code, the current line is highlighted in the cell. You can view variable values in the variable explorer pane in the right sidebar.

When you step through a function, local function variables appear in the variable pane, marked `[local]`.

## Step into workspace files

You can set breakpoints and step into functions defined in other workspace files when you [Enable tabs for notebooks and files](<notebooks_manage.md#enable-tabs>). To step into a function, click the step in icon ![Arrow down dot icon.](<../_media/arrowdowndoticon_90ecce_7f4c2b.svg>). If the function is defined in another workspace file, the debugger will open that file in a new tab.



Note

- The debugger can only step into functions defined in files in the workspace. Stepping into Python libraries or other notebooks is not yet supported.
- If you edit external files after they're imported, the notebook session might still use the old version of the module. To ensure that edits to imported modules take effect during debugging, use [autoreload for Python modules](<../06_Data_guides/workspace_modules.md#autoreload-for-python-modules>) in Databricks Runtime 18.0+ or serverless compute environment version 4+.

## Debug console

When you start a debugging session, the debug console automatically appears in the bottom panel. This console allows you to execute Python code to inspect or manipulate variables when paused at a breakpoint. Code executed in the main notebook does not run during a debugging session. To run code in the console, press **Enter**. For multi-line expressions, use **Shift + Enter** to move to a new line.



Note

- The debug console is designed for quick evaluations and times out if the code execution exceeds 15 seconds.
- The `display` command is not supported in the debug console. To view sample data from a DataFrame, use `df.show()` for PySpark DataFrames or `df.head()` for Pandas DataFrames.

## Variable explorer

You can use the variable explorer panel ![the variable explorer icon](<../_media/variable_explorer_icon_6f778a_76d95d.png>) on the right side to view the values of your variables. Clicking **Inspect** automatically executes code in the debug console to output the value of your variable.

![example variable explorer panel](<../_media/variable_explorer_example_21b0b1_edf3e1.png>)

To filter the display, enter text into the search box. The list is automatically filtered as you type.

For Python on Databricks Runtime 12.2 LTS and above, the variables update as a cell runs. For Scala, R, and for Python on Databricks Runtime 11.3 LTS and below, variables update after a cell finishes running.

## Terminate a debugger session

To end the debugging session, click ![debugger stop button](<../_media/debugger_stop_35d77f_562685.png>) at the upper-left of the cell or click ![notebook stop button](<../_media/stop_button_9f17d5_b17f66.png>) at the top of the notebook. The debug session also automatically terminates after 30 minutes if the user does not use the debugging toolbar or debug console.

## Debug with Genie Code

Genie Code can diagnose errors and suggest fixes in your notebook code. See [Genie Code command shortcuts for notebooks](<../11_Genie/code_assistant/_index.md>) for more information.

## Limitations

See [Known limitations of Databricks notebooks](<notebook_limitations.md>) for more information.
