---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_workflows/05_Handle_errors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Databricks notebooks and modularize code - Handle errors

[← Pass structured data between notebooks](<04_Pass_structured_data_between_noteb.md>) · [Run multiple notebooks concurrently →](<06_Run_multiple_notebooks_concurrentl.md>) · section 5/6 of [Orchestrate Databricks notebooks and modularize code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Orchestrate Databricks notebooks and modularize code with Lakeflow Jobs, dbutils.notebook.run(), %run, and workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section illustrates how to handle errors.

### Python

```python
# Errors throw a WorkflowException.

def run_with_retry(notebook, timeout, args = {}, max_retries = 3):
  num_retries = 0
  while True:
    try:
      return dbutils.notebook.run(notebook, timeout, args)
    except Exception as e:
      if num_retries > max_retries:
        raise e
      else:
        print("Retrying error", e)
        num_retries += 1

run_with_retry("LOCATION_OF_CALLEE_NOTEBOOK", 60, max_retries = 5)
```

### Scala

```scala
// Errors throw a WorkflowException.

import com.databricks.WorkflowException

// Since dbutils.notebook.run() is just a function call, you can retry failures using standard Scala try-catch
// control flow. Here, we show an example of retrying a notebook a number of times.
def runRetry(notebook: String, timeout: Int, args: Map[String, String] = Map.empty, maxTries: Int = 3): String = {
  var numTries = 0
  while (true) {
    try {
      return dbutils.notebook.run(notebook, timeout, args)
    } catch {
      case e: WorkflowException if numTries < maxTries =>
        println("Error, retrying: " + e)
    }
    numTries += 1
  }
  "" // not reached
}

runRetry("LOCATION_OF_CALLEE_NOTEBOOK", timeout = 60, maxTries = 5)
```
