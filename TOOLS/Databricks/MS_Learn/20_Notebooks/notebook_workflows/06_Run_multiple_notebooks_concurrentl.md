---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_workflows/06_Run_multiple_notebooks_concurrentl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Databricks notebooks and modularize code - Run multiple notebooks concurrently

[← Handle errors](<05_Handle_errors.md>) · [overview ↑](<_index.md>) · section 6/6 of [Orchestrate Databricks notebooks and modularize code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Orchestrate Databricks notebooks and modularize code with Lakeflow Jobs, dbutils.notebook.run(), %run, and workspace files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can run multiple notebooks at the same time by using standard Scala and Python constructs such as Threads ([Scala](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.html), [Python](https://docs.python.org/3/library/threading.html)) and Futures ([Scala](https://docs.scala-lang.org/overviews/core/futures.html), [Python](https://docs.python.org/3/library/multiprocessing.html)). The example notebooks demonstrate how to use these constructs.

1. Download the following four notebooks. The notebooks are written in Scala.
2. Import the notebooks into a single folder in the workspace.
3. Run the **Run concurrently** notebook.

#### Run concurrently notebook

[Get notebook](https://docs.databricks.com/notebooks/source/concurrent-notebooks.html)

#### Run in parallel notebook

[Get notebook](https://docs.databricks.com/notebooks/source/parallel-notebooks.html)

#### Testing notebook

[Get notebook](https://docs.databricks.com/notebooks/source/testing.html)

#### Testing-2 notebook

[Get notebook](https://docs.databricks.com/notebooks/source/testing-2.html)
