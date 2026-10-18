---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python/01_Tutorials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for Python developers - Tutorials

[← overview](<_index.md>) · [Python APIs →](<02_Python_APIs.md>) · section 1/5 of [Azure Databricks for Python developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about developing notebooks and jobs in Azure Databricks using the Python language. This article provides links to tutorials and key references and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/python](https://learn.microsoft.com/en-us/azure/databricks/languages/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The below tutorials provide example code and notebooks to learn about common workflows. See [Import a notebook](<../../20_Notebooks/notebook_export_import.md#import-a-notebook>) for instructions on importing notebook examples into your workspace.

### Data engineering

- [Tutorial: Load and transform data using Apache Spark DataFrames](<../../22_Apache_Spark/dataframes/_index.md>) provides a walkthrough to help you learn about Apache Spark DataFrames for data preparation and analytics.
- [Tutorial: Create and manage Delta Lake tables](<../../21_Tables/tutorial/_index.md>).
- [Tutorial: Build an ETL pipeline using change data capture](<../../07_Data_Engineering/tutorial_pipelines/_index.md>).

### Data science and machine learning

- Getting started with Apache Spark DataFrames for data preparation and analytics: [Tutorial: Load and transform data using Apache Spark DataFrames](<../../22_Apache_Spark/dataframes/_index.md>)
- [Tutorial: End-to-end classic ML models on Azure Databricks](<../../15_Machine_learning/end_to_end_example.md>). For additional examples, see [Machine learning on Azure Databricks](<../../15_Machine_learning/machine_learning.md>).
- [AutoML](<../../15_Machine_learning/automl.md>) lets you get started quickly with developing machine learning models on your own datasets. Its glass-box approach generates notebooks with the complete machine learning workflow, which you may clone, modify, and rerun.
- [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>)

### Debug in Python notebooks

The example notebook illustrates how to use the Python debugger (pdb) in Databricks notebooks. To use the Python debugger, you must be running Databricks Runtime 11.3 LTS or above.

With Databricks Runtime 12.2 LTS and above, you can use [variable explorer](<../../20_Notebooks/debugger.md#variable-explorer>) to track the current value of Python variables in the notebook UI. You can use variable explorer to observe the values of Python variables as you step through breakpoints.

#### Python debugger example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/python-debugger.html)

Note

`breakpoint()` is [not supported in IPython](https://github.com/ipython/ipykernel/issues/897) and thus does not work in Databricks notebooks. You can use `import pdb; pdb.set_trace()` instead of `breakpoint()`.
