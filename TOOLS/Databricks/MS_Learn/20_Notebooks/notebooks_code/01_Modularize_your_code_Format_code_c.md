---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebooks_code/01_Modularize_your_code_Format_code_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop code in Databricks notebooks - Modularize your code + Format code cells

[← overview](<_index.md>) · [Code languages in notebooks →](<02_Code_languages_in_notebooks.md>) · section 1/3 of [Develop code in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Develop code in Databricks notebooks: format Python and SQL cells, mix languages with magic commands, run SQL in parallel, and modularize code with files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Modularize your code

With Databricks Runtime 11.3 LTS and above, you can create and manage source code files in the Azure Databricks workspace, and then import these files into your notebooks as needed.

For more information on working with source code files, see [Share code between Databricks notebooks](<../share_code.md>) and [Work with Python and R modules](<../../06_Data_guides/workspace_modules.md>).

Azure Databricks provides tools that allow you to format Python and SQL code in notebook cells. These tools reduce the effort to keep your code formatted and help to enforce the same coding standards across your notebooks.

### Python black formatter library

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Azure Databricks supports Python code formatting using [black](https://black.readthedocs.io/en/stable/) within the notebook. The notebook must be attached to a cluster with `black` and `tokenize-rt` Python packages installed.

On Databricks Runtime 11.3 LTS and above, Azure Databricks preinstalls `black` and `tokenize-rt`. You can use the formatter directly without needing to install these libraries.

On Databricks Runtime 10.4 LTS and below, you must install `black==22.3.0` and `tokenize-rt==4.2.1` from PyPI on your notebook or cluster to use the Python formatter. You can run the following command in your notebook:

```
%pip install black==22.3.0 tokenize-rt==4.2.1
```

or [install the library on your cluster](<../../18_Compute/cluster_libraries.md>).

For more details about installing libraries, see [Python environment management](<../../18_Compute/libraries/03_Python_environment_management.md#python-environment-management>).

For files and notebooks in Databricks Git folders, you can configure the Python formatter based on the `pyproject.toml` file. To use this feature, create a `pyproject.toml` file in the Git folder root directory and configure it according to the [Black configuration format](https://black.readthedocs.io/en/stable/usage_and_configuration/the_basics.html#configuration-format). Edit the [tool.black] section in the file. The configuration is applied when you format any file and notebook in that Git folder.

### How to format Python and SQL cells

You must have [CAN EDIT permission](<../notebooks_collaborate.md#notebook-permissions>) on the notebook to format code.

Azure Databricks uses a custom SQL formatter to format SQL and the [black](https://github.com/psf/black) code formatter for Python.

You can trigger the formatter in the following ways:

- **Format a single cell**

  - Keyboard shortcut: Press **Cmd+Shift+F**.
  - Command context menu:
    - Format SQL cell: Select **Format SQL** in the command context dropdown menu of a SQL cell. This menu item is visible only in SQL notebook cells or those with a `%sql` [language magic](#language-magic).
    - Format Python cell: Select **Format Python** in the command context dropdown menu of a Python cell. This menu item is visible only in Python notebook cells or those with a `%python` [language magic](#language-magic).
  - Notebook **Edit** menu: Select a Python or SQL cell, and then select **Edit > Format Cell(s)**.
- **Format multiple cells**

  [Select multiple cells](<../basic_editing/05_Cell_actions.md#run-selected-cells>) and then select **Edit > Format Cell(s)**. If you select cells of more than one language, only SQL and Python cells are formatted. This includes those that use `%sql` and `%python`.
- **Format all Python and SQL cells in the notebook**

  Select **Edit > Format Notebook**. If your notebook contains more than one language, only SQL and Python cells are formatted. This includes those that use `%sql` and `%python`.

To customize how your SQL queries are formatted, see [Custom format SQL statements](<../../09_Data_warehousing/custom_format.md>).

### Limitations of code formatting

- Black enforces [PEP 8](https://peps.python.org/pep-0008/) standards for 4-space indentation. Indentation is not configurable.
- Formatting embedded Python strings inside a SQL UDF is not supported. Similarly, formatting SQL strings inside a Python UDF is not supported.
