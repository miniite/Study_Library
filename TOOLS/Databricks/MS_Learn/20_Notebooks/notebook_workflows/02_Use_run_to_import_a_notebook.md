---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_workflows/02_Use_run_to_import_a_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Databricks notebooks and modularize code - Use `%run` to import a notebook

[← Orchestration and code modularization methods](<01_Orchestration_and_code_modularizat.md>) · [Use `dbutils.notebook.run` to start a new job →](<03_Use_dbutils_notebook_run_to_start.md>) · section 2/6 of [Orchestrate Databricks notebooks and modularize code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Orchestrate Databricks notebooks and modularize code with Lakeflow Jobs, dbutils.notebook.run(), %run, and workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this example, the first notebook defines a function, `reverse`, which is available in the second notebook after you use the `%run` magic to execute `shared-code-notebook`.

![Shared code notebook](<../../_media/shared_code_notebook_836d3b_fe1da2.png>)

![Notebook import example](<../../_media/notebook_import_example_26f65a_15a913.png>)

Because both notebooks are in the same directory in the workspace, use the prefix `./` in `./shared-code-notebook` to indicate that the path should be resolved relative to the currently running notebook. You can organize notebooks into directories, such as `%run ./dir/notebook`, or use an absolute path like `%run /Users/username@organization.com/directory/notebook`.

Note

- `%run` must be in a cell *by itself*, because it runs the entire notebook inline.
- You *cannot* use `%run` to run a Python file and `import` the entities defined in that file into a notebook. To import from a Python file, see [Modularize your code using files](<../share_code.md#reference-source-code-files-using-git>). Or, package the file into a Python library, create an Azure Databricks [library](<../../18_Compute/libraries/_index.md>) from that Python library, and [install the library into the cluster](<../../18_Compute/cluster_libraries.md#install-libraries>) you use to run your notebook.
- When you use `%run` to run a notebook that contains widgets, by default the specified notebook runs with the widget's default values. You can also pass values to widgets; see [Use Databricks widgets with %run](<../widgets/_index.md>).
