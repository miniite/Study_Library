---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/06_Notebook_utility_dbutils_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Notebook utility (dbutils.notebook)

[← Jobs utility (dbutils.jobs)](<05_Jobs_utility_dbutils_jobs.md>) · [Secrets utility (dbutils.secrets) →](<07_Secrets_utility_dbutils_secrets.md>) · section 6/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The notebook utility module contains commands to chain together notebooks and act on their results. See [Orchestrate Databricks notebooks and modularize code](<../../20_Notebooks/notebook_workflows/_index.md>).

The following table lists the available commands for this utility, which you can retrieve using `dbutils.notebook.help()`.

| Command | Description |
| --- | --- |
| [exit](#dbutils-workflow-exit) | Exits a notebook with a value |
| [run](#dbutils-workflow-run) | Runs a notebook and returns its exit value |

### exit command (dbutils.notebook.exit)

`exit(value: String): void`

Exits a notebook with a value.

To display complete help for this command, run:

```
dbutils.notebook.help("exit")
```

#### Example

This example exits the notebook with the value `Exiting from My Other Notebook`.

##### Python

```python
dbutils.notebook.exit("Exiting from My Other Notebook")

# Notebook exited: Exiting from My Other Notebook
```

##### R

```r
dbutils.notebook.exit("Exiting from My Other Notebook")

# Notebook exited: Exiting from My Other Notebook
```

##### Scala

```scala
dbutils.notebook.exit("Exiting from My Other Notebook")

// Notebook exited: Exiting from My Other Notebook
```

Note

If the run has a query with [structured streaming](<../../07_Data_Engineering/production_5d6866/_index.md>) running in the background, calling `dbutils.notebook.exit()` does not terminate the run. The run will continue to execute for as long as the query is executing in the background. You can stop the query running in the background by clicking **Cancel** in the cell of the query or by running `query.stop()`. When the query stops, you can terminate the run with `dbutils.notebook.exit()`.

### run command (dbutils.notebook.run)

`run(path: String, timeoutSeconds: int, arguments: Map): String`

Runs a notebook and returns its exit value. The notebook will run in the current cluster.

Note

The maximum length of the string value returned from the `run` command is 5 MB. See [Get the output for a single run](https://docs.databricks.com/api/workspace/jobs) (`GET /jobs/runs/get-output`).

To display complete help for this command, run:

```
dbutils.notebook.help("run")
```

#### Example

This example runs a notebook named `My Other Notebook` in the same location as the calling notebook. The called notebook ends with the line of code `dbutils.notebook.exit("Exiting from My Other Notebook")`. If the called notebook does not finish running within 60 seconds, an exception is thrown.

##### Python

```python
dbutils.notebook.run("My Other Notebook", 60)

# Out[14]: 'Exiting from My Other Notebook'
```

##### Scala

```scala
dbutils.notebook.run("My Other Notebook", 60)

// res2: String = Exiting from My Other Notebook
```
