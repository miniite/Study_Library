---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_workflows/03_Use_dbutils_notebook_run_to_start"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Databricks notebooks and modularize code - Use `dbutils.notebook.run` to start a new job

[← Use `%run` to import a notebook](<02_Use_run_to_import_a_notebook.md>) · [Pass structured data between notebooks →](<04_Pass_structured_data_between_noteb.md>) · section 3/6 of [Orchestrate Databricks notebooks and modularize code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Orchestrate Databricks notebooks and modularize code with Lakeflow Jobs, dbutils.notebook.run(), %run, and workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run a notebook and return its exit value. The method starts an ephemeral job that runs immediately.

The methods available in the `dbutils.notebook` API are `run` and `exit`. Both parameters and return values must be strings.

**`run(path: String, timeout_seconds: int, arguments: Map): String`**

The `timeout_seconds` parameter controls the timeout of the run (0 means no timeout). The call to
`run` throws an exception if it doesn't finish within the specified time. If Azure Databricks is down for more than 10 minutes,
the notebook run fails regardless of `timeout_seconds`.

The `arguments` parameter sets widget values of the target notebook. Specifically, if the notebook you are running has a widget
named `A`, and you pass a key-value pair `("A": "B")` as part of the arguments parameter to the `run()` call,
then retrieving the value of widget `A` will return `"B"`. You can find the instructions for creating and
working with widgets in the [Databricks widgets](<../widgets/_index.md>) page.

Note

- The `arguments` parameter accepts only Latin characters (ASCII character set). Using non-ASCII characters returns an error.
- Jobs created using the `dbutils.notebook` API must complete in 30 days or less.

### `run` usage

#### Python

```python
dbutils.notebook.run("notebook-name", 60, {"argument": "data", "argument2": "data2", ...})
```

#### Scala

```scala
dbutils.notebook.run("notebook-name", 60, Map("argument" -> "data", "argument2" -> "data2", ...))
```
