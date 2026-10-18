---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/pandas_on_spark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pandas/pandas-on-spark"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pandas API on Spark

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/pandas/pandas-on-spark)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the pandas API on Spark to access data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pandas/pandas-on-spark](https://learn.microsoft.com/en-us/azure/databricks/pandas/pandas-on-spark); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available on clusters that run Databricks Runtime 10.0 and above. For clusters that run Databricks Runtime 9.1 LTS and below, use [Koalas](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/koalas) instead.

Commonly used by data scientists, [pandas](https://pandas.pydata.org) is a Python package that provides easy-to-use data structures and data analysis tools for the Python programming language. However, pandas does not scale out to big data. Pandas API on Spark fills this gap by providing pandas equivalent APIs that work on Apache Spark. Pandas API on Spark is useful not only for pandas users but also PySpark users, because pandas API on Spark supports many tasks that are difficult to do with PySpark, for example plotting data directly from a PySpark DataFrame.

## Requirements

Pandas API on Spark is available beginning in Apache Spark 3.2 (which is included beginning in Databricks Runtime 10.0) by using the following `import` statement:

```python
import pyspark.pandas as ps
```

## Notebook

The following notebook shows how to migrate from pandas to pandas API on Spark.

#### pandas to pandas API on Spark notebook

[Get notebook](https://docs.databricks.com/notebooks/source/pandas-to-pandas-api-on-spark-in-10-minutes.html)

## Additional resources

- [Pandas API on Spark overview](https://spark.apache.org/pandas-on-spark/)
- [Pandas API on Spark user guide](https://spark.apache.org/docs/latest/api/python/tutorial/pandas_on_spark/index.html)
- [Migrating from Koalas to pandas API on Spark](https://spark.apache.org/docs/latest/api/python/migration_guide/koalas_to_pyspark.html)
- [Pandas API on Spark reference](https://spark.apache.org/docs/latest/api/python/reference/pyspark.pandas/index.html)
