---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/08_Python_error_highlighting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Python error highlighting

[← Personalized autocomplete](<07_Personalized_autocomplete.md>) · [Use keyboard shortcuts →](<09_Use_keyboard_shortcuts.md>) · section 8/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![example for code actions on syntax error highlighting](<../../_media/syntax_error_quick_fix_82ef17_51d7ac.gif>)

Workspaces with [Partner-powered AI features](<../../11_Genie/partner_powered.md>) enabled can also select **Fix with Assistant** for AI-assisted suggestions.

Databricks notebooks support the following error highlighting:

- **Python syntax error highlighting**: Any syntax errors in Python code cells are highlighted in red. If possible, Genie Code suggests a quick fix for you. This is supported for compute running Databricks Runtime 12.1 and above or serverless compute. You can configure syntax error highlighting with `pyproject.toml` files. See [Configure Python syntax highlighting](#pyproject).
- **Python format error highlighting**: Python code formatting errors and warnings are underlined in yellow or red, depending on severity. This can help identify formatting issues such as unexpected indentation, long line length, and more. Hover over the syntax warnings to see more information. This is supported for compute running Databricks Runtime 12.1 and above or serverless compute.
- **Python type error highlighting**: Type checking can improve code quality, readability, and maintainability in Python and PySpark projects. Type checkers can flag errors related to non-existent attributes, missing arguments, and mismatched arguments in function calls before code execution. Hover over the highlighted warnings to see more information. This is supported for compute running Databricks Runtime 16.0 and above or serverless environment 2.

### Enable Python error highlighting

To turn on or turn off error highlighting, do the following:

1. Click your username at the upper-right of the workspace, then click **Settings** in the drop-down list.
2. In the **Settings** sidebar, select **Developer**.
3. Toggle the setting for **Python syntax error highlighting** (under **Code editor**), **Python format error highlighting** (under **Experimental features**), and/or **Python type error highlighting** (under **Experimental features**).

### Configure Python syntax highlighting

When a notebook is [connected to compute](<../notebook_compute.md#attach>) running Databricks Runtime 16.4 or above or serverless environment version 3 or above, you can customize the behavior of syntax highlighting by creating a `pyproject.toml` file. For a given notebook, the closest `pyproject.toml` file in its direct ancestor path in the Workspace File System is used. If one can't be found in the ancestor path, then a `pyproject.toml` file in the current user's home folder is used.

For example, if you have a notebook with the path `a/b/c/d/notebook.py` and there are `pyproject.toml` files at `a/b/pyproject.toml` and `a/b/c/pyproject.toml` then the second one is used because it is closer. A `pyproject.toml` file at `/a/b/c/e/pyproject.toml` would not be considered because it is not in the *direct* ancestor path.

Azure Databricks uses standard syntax for `pyproject.toml` files. For example, you can refer to the [Ruff documentation](https://docs.astral.sh/ruff/configuration/) to see how to configure the Ruff linter with a `pyproject.toml` file.

Currently, Azure Databricks only supports configuring `ruff`, `pylint`, `pyright` and `flake8` for linting through `pyproject.toml`.

To enable a linter, the `pyproject.toml` file must have a `[tool.<name-of-linter>]` block.

To explicitly disable a linter, add the following block:

```toml
[tool.<name-of-linter>]
disabled=true
```

You can also disable Azure Databricks-written syntax highlighting rules with a block such as:

```toml
[tool.databricks]
disabled_rules = ['DB01', 'DB03']
```

Because Flake8 expects a configuration in a different format, you have to pass in the configuration for Flake8 as a string:

```toml
[tool.flake8]
config = """ \
[flake8] \
extend_ignore = E303 \
"""
```

## Customize SQL formatting

You can customize settings for SQL formatting in the new SQL editor and the notebook editor. Click **View > Developer Settings**. Scroll down to **SQL Format** and specify your settings.


