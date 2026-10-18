---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_workflows/01_Orchestration_and_code_modularizat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Databricks notebooks and modularize code - Orchestration and code modularization methods

[← overview](<_index.md>) · [Use `%run` to import a notebook →](<02_Use_run_to_import_a_notebook.md>) · section 1/6 of [Orchestrate Databricks notebooks and modularize code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Orchestrate Databricks notebooks and modularize code with Lakeflow Jobs, dbutils.notebook.run(), %run, and workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares the methods available for orchestrating notebooks and modularizing code in notebooks.

| Method | Use case | Notes |
| --- | --- | --- |
| [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) | Notebook orchestration (recommended) | Recommended method for orchestrating notebooks. Supports complex workflows with task dependencies, scheduling, and triggers. Provides a robust and scalable approach for production workloads, but requires setup and configuration. |
| [dbutils.notebook.run()](#notebook-run) | Notebook orchestration | Use `dbutils.notebook.run()` if Jobs cannot support your use case, such as dynamically running a notebook based on a metadata file (metadata-driven ETL). Starts a new ephemeral job for each call, which can increase overhead and lacks advanced scheduling features. |
| [Workspace files](<../share_code.md>) | Code modularization (recommended) | Recommended method for modularizing code. Modularize code into reusable code files stored in the workspace. Supports version control with repos and integration with IDEs for better debugging and unit testing. Requires additional setup to manage file paths and dependencies. |
| [%run](#run) | Code modularization | Use `%run` if you can't access workspace files. Import functions or variables from other notebooks by executing them inline. Useful for prototyping but can lead to tightly coupled code that's harder to maintain. Does not support parameter passing or version control. |

### `%run` vs. `dbutils.notebook.run()`

The `%run` command allows you to include another notebook within a notebook. You can use `%run` to modularize your code by putting supporting functions in a separate notebook. You can also use it to concatenate notebooks that implement the steps in an analysis. When you use `%run`, the called notebook is immediately executed and the functions and variables defined in it become available in the calling notebook.

The `dbutils.notebook` API complements `%run` because it lets you pass parameters to and return values from a notebook. This allows you to build complex workflows and pipelines with dependencies. For example, you can get a list of files in a directory and pass the names to another notebook, which is impossible with `%run`. You can also create if-then-else workflows based on return values.

Unlike `%run`, the `dbutils.notebook.run()` method starts a new job to run the notebook.

Like all of the `dbutils` APIs, these methods are available only in Python and Scala. However, you can use `dbutils.notebook.run()` to invoke an R notebook.
