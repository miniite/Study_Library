---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/load_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data for machine learning and deep learning

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about loading data for machine learning and deep learning workflows in Databricks, including preparing data for distributed training.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers information about loading data specifically for ML and DL applications. For general information about loading data, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).

## Store files for data loading and model checkpointing

Machine learning applications may need to use shared storage for data loading and model checkpointing. This is particularly important for distributed deep learning.

Azure Databricks provides [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>), a unified governance solution for data and AI assets. You can use Unity Catalog for accessing data on a cluster using both Spark and local file APIs.

## Load tabular data

You can load tabular machine learning data from [tables](<../21_Tables/tables.md>) or files (for example, see [Read and write CSV files](<../06_Data_guides/csv/_index.md>)). You can convert Apache Spark DataFrames into pandas DataFrames using the [PySpark method](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/topandas) `toPandas()`, and then optionally convert to NumPy format using the [PySpark method](https://spark.apache.org/docs/latest/api/python/reference/pyspark.pandas/api/pyspark.pandas.DataFrame.to_numpy.html) `to_numpy()`.

## Prepare data to fine tune large language models

You can prepare your data for fine-tuning open source large language models with [Hugging Face Transformers](https://huggingface.co/docs/transformers/index) and [Hugging Face Datasets](https://huggingface.co/docs/datasets/index).

[Prepare data for fine tuning Hugging Face models](<load_data_8511d6.md>)

## Prepare data for distributed deep learning training

This section covers preparing data for [distributed deep learning training](<ddl_data.md>).

For very large datasets that do not fit in memory, use streaming approaches:

- [PyTorch IterableDataset](https://docs.pytorch.org/docs/stable/data.html#iterable-style-datasets) for custom streaming logic.
- [Hugging Face datasets](https://huggingface.co/docs/datasets/stream) with streaming for datasets hosted on the Hub or in volumes.
- [Ray Data](https://docs.ray.io/en/latest/data/data.html) for distributed batch data processing.
