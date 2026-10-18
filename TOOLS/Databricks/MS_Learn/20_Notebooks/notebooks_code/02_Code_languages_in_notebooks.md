---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebooks_code/02_Code_languages_in_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop code in Databricks notebooks - Code languages in notebooks

[← Modularize your code + Format code cells](<01_Modularize_your_code_Format_code_c.md>) · [Use magic commands →](<03_Use_magic_commands.md>) · section 2/3 of [Develop code in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Develop code in Databricks notebooks: format Python and SQL cells, mix languages with magic commands, run SQL in parallel, and modularize code with files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Set default language

The default language for the notebook appears below the notebook name.

![Notebook default language](<../../_media/toolbar_40a077_8e806a.png>)

To change the default language, click the language button and select the new language from the dropdown menu. To ensure that existing commands continue to work, commands of the previous default language are automatically prefixed with a language magic command.

### Mix languages

By default, cells use the default language of the notebook. You can override the default language in a cell by clicking the language button and selecting a language from the dropdown menu.

![Cell language drop down](<../../_media/cell_language_button_804c03_964568.png>)

Alternatively, you can use the language magic command `%<language>` at the beginning of a cell. The supported magic commands are: `%python`, `%r`, `%scala`, and `%sql`.

Note

When you invoke a language magic command, the command is dispatched to the REPL in the execution context for the notebook. Variables defined in one language (and hence in the REPL for that language) are not available in the REPL of another language. REPLs can share state only through external resources such as files in DBFS or objects in object storage.

Notebooks also support a few auxiliary magic commands:

- `%sh`: Allows you to run shell code in your notebook. To fail the cell if the shell command has a non-zero exit status, add the `-e` option. This command runs only on the Apache Spark driver, and not the workers. To run a shell command on all nodes, use an [init script](<../../18_Compute/init_scripts.md>).
- `%fs`: Allows you to use `dbutils` filesystem commands. For example, to run the `dbutils.fs.ls` command to list files, you can specify `%fs ls` instead. For more information, see [Work with files on Azure Databricks](<../../06_Data_guides/files_9adc0c/_index.md>).
- `%md`: Allows you to include various types of documentation, including text, images, and mathematical formulas and equations. See the next section.

### SQL syntax highlighting and autocomplete in Python commands

Syntax highlighting and SQL [autocomplete](<../notebook_editor/_index.md>) are available when you use SQL inside a Python command, such as in a `spark.sql` command.

### Explore SQL cell results

In a Databricks notebook, results from a SQL language cell are automatically made available as an implicit DataFrame assigned to the variable `_sqldf`. You can then use this variable in any Python and SQL cells you run afterward, regardless of their position in the notebook.

Note

This feature has the following limitations:

- The `_sqldf` variable is not available in notebooks that use a [SQL warehouse](<../../18_Compute/sql_warehouse.md>) for compute.
- Using `_sqldf` in subsequent Python cells is supported in Databricks Runtime 13.3 and above.
- Using `_sqldf` in subsequent SQL cells is only supported on Databricks Runtime 14.3 and above.
- If the query uses the keywords `CACHE TABLE` or `UNCACHE TABLE`, the `_sqldf` variable is not available.

The screenshot below shows how `_sqldf` can be used in subsequent Python and SQL cells:

![sql results dataframe](<../../_media/sqldf_python_sql_02937c_4604af.png>)

Important

The variable `_sqldf` is reassigned each time a SQL cell is run. On supported compute, use a [custom output name](#name-sql-cell-results) to keep a reference to a specific result. On other compute that supports `_sqldf`, assign the result to a new variable name before you run the next SQL cell:

#### Python

```python
new_dataframe_name = _sqldf
```

#### SQL

```sql
ALTER VIEW _sqldf RENAME TO new_dataframe_name
```

### Name SQL cell results

You can assign a custom name to the result of a SQL cell in notebooks connected to compute running Databricks Runtime 18.2 or above, or in serverless notebooks running [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) or above. SQL warehouses do not support custom SQL result names.

To name a result, add `--name <identifier>` to the `%sql` magic command on the first non-empty line of the cell. Use a valid Python identifier that starts with a letter or underscore and contains only letters, digits, and underscores. The identifier must be the last item on the line.

When `_sqldf` is supported for the compute and query, it remains available for compatibility and refers to the most recently run SQL cell result.

You can also rename a result directly in the result banner by clicking the result name.

![SQL cell output saved as nyc_taxi_trips in the result banner.](<../../_media/name_sql_cell_results_1799c0_fbd555.png>)

Renaming adds or updates `%sql --name <identifier>` in the cell. If the cell is no longer the source of `_sqldf`, rerun the cell to create the renamed result.

### Run SQL cells in parallel

While a command is running and your notebook is attached to an interactive cluster, you can run a SQL cell simultaneously with the current command. The SQL cell is executed in a new, parallel session.

To run a cell in parallel:

1. [Run the cell](<../run_notebook.md>).
2. Click **Run now**. The cell is immediately executed.

   ![Run a SQL cell in parallel with current running cell.](<../../_media/parallel_sql_execution_5770f9_5d998b.png>)

Because the cell is run in a new session, temporary views, UDFs, and the [implicit Python DataFrame](#implicit-sql-df) (`_sqldf`) are not supported for cells that are executed in parallel. In addition, the default catalog and database names are used during parallel execution. If your code refers to a table in a different catalog or database, you must specify the table name using three-level namespace (`catalog`.`schema`.`table`).

### Run SQL cells on a SQL warehouse

You can run SQL commands in a Databricks notebook on a [SQL warehouse](<../../18_Compute/sql_warehouse.md>), a type of compute that is optimized for SQL analytics. See [Use a notebook with a SQL warehouse](<../notebook_compute.md#notebook-sql-warehouse>).
