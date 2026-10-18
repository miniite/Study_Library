---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/connect_spark_ray"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Combine Ray and Spark in the same environment on Azure Databricks

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray)

<!-- explainer:start -->
> **From Microsoft Learn** - Using Ray and Spark engines on Databricks provides a powerful solution for distributing nearly any Python application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Azure Databricks, you can run Ray and Spark operations in the same execution environment to leverage the strengths of both distributed computing engines.

Ray and Spark integration is supported by Delta Lake and Unity Catalog, which provide robust data management, secure access, and lineage tracking.

This article shows you how to connect Ray and Spark operations according to the following use cases:

- **Write Spark data to Ray data**: Efficiently transfer data in-memory to Ray.
- **Write Ray data to Spark**: Output data from Ray back to Delta Lake or other storage solutions to ensure compatibility and access.
- **Connect external Ray applications to Unity Catalog**: Connect Ray applications outside of Databricks to load data from a Databricks Unity Catalog table.

For more information on when to use Ray, Spark, or both, see [When to use Spark vs. Ray](<../spark_ray_overview.md>).

## Sections (read in order)

1. [Create a distributed Ray dataset from a Spark DataFrame](<01_Create_a_distributed_Ray_dataset_f.md>)
2. [Write Ray Data to Spark](<02_Write_Ray_Data_to_Spark.md>)
3. [Write data from Ray core applications to Spark](<03_Write_data_from_Ray_core_applicati.md>)
4. [Connect external Ray applications to Databricks](<04_Connect_external_Ray_applications.md>)
