---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/databricks-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug code using Databricks Connect for the Databricks IDE extension

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/databricks-connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to debug code by using the Databricks Connect integration in the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/databricks-connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/databricks-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use the [Databricks Connect](<python_f334b5.md>) integration in the Databricks IDE extension to run and debug individual Python (`.py`) files. For information about the extension, see [Databricks IDE extension](<vscode_ext.md>).

The Databricks Connect integration also allows you to run and debug notebook cells. See [Run and debug notebook cells with Databricks Connect using the Databricks IDE extension](<notebooks.md>).

## Requirements

Before you can use Databricks Connect from within the Databricks IDE extension, you must first meet the [Databricks Connect requirements](<requirements.md>). These requirements include things such as a Unity Catalog-enabled workspace and compute requirements. When you set up your Python environment using the extension, the correct version of Python is installed for you. See [Set up your Python environment and Databricks Connect](<configure/_index.md>).

## Set up your Python environment and install Databricks Connect

You can use the extension to easily set up a local Python environment that matches your target compute. It builds a local `.venv` (managed by [uv](https://docs.astral.sh/uv)) whose Python version and package set match the runtime or serverless version, and installs a compatible version of Databricks Connect as part of the setup.

In the **Configuration** view of the extension, click **Set up Python environment** and select compute. For details, including the Azure Databricks CLI alternative, see [Set up your Python environment and Databricks Connect](<configure/_index.md>).

After Databricks Connect is installed, if the red **Databricks Connect disabled** button appears in the Visual Studio Code status bar, click it and complete the on-screen instructions to enable it. When the **Databricks Connect enabled** button appears, you are ready to use Databricks Connect.

Note

If you use Poetry, you can synchronize your `pyproject.toml` and `poetry.lock` files with the installed Databricks Connect package (and its dependencies) by running the following command. Be sure to replace `16.4.1` with the version of the Databricks Connect package that matches the one that was installed by the Databricks IDE extension for your project.

```bash
poetry add databricks-connect==16.4.1
```

## Run or debug your Python code

After you enable Databricks Connect, run or debug your Python file (`.py`):

1. In your project, open the Python file that you want to run or debug.
2. Set any debugging breakpoints within the Python file.
3. Click the **Run on Databricks** icon next to the list of editor tabs, and then click **Debug current file with Databricks Connect**.

   ![Debug current file from icon](<../_media/debug_current_file_icon_e4a913_db729c.png>)

   The output appears in the **Debug Console** pane.

   You can also right-click the `.py` file, and then click **Run on Databricks** > **Debug current file with Databricks Connect**.

   ![Debug current file from context menu](<../_media/debug_current_file_context_7f4e69_b435a7.png>)
