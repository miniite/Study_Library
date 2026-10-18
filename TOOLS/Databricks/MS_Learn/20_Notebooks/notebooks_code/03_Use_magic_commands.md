---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebooks_code/03_Use_magic_commands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop code in Databricks notebooks - Use magic commands

[← Code languages in notebooks](<02_Code_languages_in_notebooks.md>) · [overview ↑](<_index.md>) · section 3/3 of [Develop code in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Develop code in Databricks notebooks: format Python and SQL cells, mix languages with magic commands, run SQL in parallel, and modularize code with files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks notebooks support various magic commands that extend functionality beyond standard syntax to simplify common tasks. Line magics are prefixed with `%` and apply to a single line. Cell magics are prefixed with `%%` and apply to the entire cell body.

| **Magic command** | **Example** | **Description** |
| --- | --- | --- |
| `%python` | `%python` `print("Hello")` | Switch cell language to Python. Executes Python code in the cell. |
| `%r` | `%r` `print("Hello")` | Switch cell language to R. Executes R code in the cell. |
| `%scala` | `%scala` `println("Hello")` | Switch cell language to Scala. Executes Scala code in the cell. |
| `%sql` | `%sql` `SELECT * FROM table` | Switch cell language to SQL. Results are available as `_sqldf` or, on supported compute, under a [custom name](#name-sql-cell-results) in subsequent Python and SQL cells. |
| `%md` | `%md` `# Title` `Content here` | Switch cell language to Markdown. Renders Markdown content in the cell. Supports text, images, formulas, and LaTeX. |
| `%pip` | `%pip install pandas` | Install Python packages (notebook-scoped). See [Notebook-scoped Python libraries](<../../18_Compute/notebooks_python_libraries/_index.md>). |
| `%run` | `%run /path/to/notebook` | Execute another notebook, importing its functions and variables. See [Notebook workflows](<../notebook_workflows/_index.md>). |
| `%fs` | `%fs ls /path` | Execute dbutils filesystem commands. Shorthand for `dbutils.fs` commands. See [Work with files](<../../06_Data_guides/files_9adc0c/_index.md>). |
| `%sh` | `%sh ls -la` | Execute shell commands. Runs only on driver node. Use `-e` to fail on error. |
| `%tensorboard` | `%tensorboard --logdir /logs` | Display TensorBoard UI inline. Available only on Databricks Runtime ML. See [TensorBoard](<../../15_Machine_learning/tensorboard.md>). |
| `%set_cell_max_output_size_in_mb` | `%set_cell_max_output_size_in_mb 10` | Set maximum cell output size. Range: 1-20 MB. Applies to all subsequent cells in notebook. |
| `%skip` | `%skip` `print("This won't run")` | Skip cell execution. Prevents the cell from running when the notebook is executed. |
| `%%profile` | `%%profile` `my_function()` | Profile Python code execution. Displays a hierarchical call tree with timing information. Requires Databricks Runtime 17.2 and above. |
| `%%oprofile` | `%%oprofile` `my_function()` | Profile object creation during cell execution. Displays a table of net new objects created, grouped by type. Requires Databricks Runtime 17.2 and above. |
| `%uv pip` | `%uv pip install simplejson` | Install and manage Python packages (notebook-scoped) with `uv` and standard pip subcommands (`install`, `uninstall`, `list`, `show`, `freeze`, `check`, `tree`). See [Faster installs with `%uv pip`](<../../18_Compute/notebooks_python_libraries/_index.md>). |

Note

**IPython Automagic**: Databricks notebooks have IPython automagic enabled by default, allowing certain commands like `pip` to work without the `%` prefix. For example, `pip install pandas` works the same as `%pip install pandas`.

Important

- Variables and state are isolated between different language REPLs. For example, Python variables are not accessible in Scala cells.
- A notebook cell can only have one cell magic command, and it must be the first line of the cell.
- `%run` must be in a cell by itself, because it runs the entire notebook inline.
- When using `%pip` on Databricks Runtime 12.2 LTS and below, place all package installation commands at the beginning of your notebook as the Python state is reset after installation.
