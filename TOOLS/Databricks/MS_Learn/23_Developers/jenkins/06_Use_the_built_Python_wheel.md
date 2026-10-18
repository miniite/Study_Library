---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins/06_Use_the_built_Python_wheel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks - Use the built Python wheel

[← Test the Python wheel's component logic](<05_Test_the_Python_wheel_s_component.md>) · [Evaluate notebook job run results →](<07_Evaluate_notebook_job_run_results.md>) · section 6/8 of [CI/CD with Jenkins on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The fifth stage of this Jenkins Pipeline, titled `Run Notebook`, runs a Python notebook that calls the logic in the built Python wheel file, as follows:

```groovy
stage('Run Notebook') {
  sh """#!/bin/bash
        ${DBCLIPATH}/databricks bundle run -t ${BUNDLETARGET} run-dabdemo-notebook
     """
  }
```

This stage runs the Databricks CLI, which in turn instructs your workspace to run a notebook job. This notebook creates a DataFrame object, passes it to the library's `with_status` function, prints the result, and report the job's run results. Create the notebook by adding a Python notebook file named `dabdaddemo_notebook.py` with the following contents in the root of your cloned repository on your local development machine:

```python
# Databricks notebook source

# COMMAND ----------

# Restart Python after installing the wheel.
dbutils.library.restartPython()

# COMMAND ----------

from dabdemo.addcol import with_status

df = (spark.createDataFrame(
  schema = ["first_name", "last_name", "email"],
  data = [
    ("paula", "white", "paula.white@example.com"),
    ("john", "baer", "john.baer@example.com")
  ]
))

new_df = with_status(df)

display(new_df)

# Expected output:
#
# +------------+-----------+-------------------------+---------+
# │first_name │last_name │email                   │status  |
# +============+===========+=========================+=========+
# │paula      │white     │paula.white@example.com │checked |
# +------------+-----------+-------------------------+---------+
# │john       │baer      │john.baer@example.com   │checked |
# +------------+-----------+-------------------------+---------+
```
