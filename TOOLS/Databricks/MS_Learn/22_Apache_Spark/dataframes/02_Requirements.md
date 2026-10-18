---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Load and transform data using Apache Spark DataFrames - Requirements

[← Python](<01_Python.md>) · [Step 1: Define variables and load CSV file →](<03_Step_1_Define_variables_and_load_C.md>) · section 2/8 of [Tutorial: Load and transform data using Apache Spark DataFrames](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to load and transform data using the Apache Spark Python (PySpark) DataFrame API, the Apache Spark Scala DataFrame API, and the SparkR SparkDataFrame API in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes](https://learn.microsoft.com/en-us/azure/databricks/getting-started/dataframes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete the following tutorial, you must meet the following requirements:

- To use the examples in this tutorial, your workspace must have [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled. Azure Databricks Free Edition and free trial workspaces have Unity Catalog enabled by default.
- The examples in this tutorial use a Unity Catalog [volume](<../../06_Data_guides/volumes/_index.md>) to store sample data. To use these examples, create a volume and use that volume's catalog, schema, and volume names to set the volume path used by the examples. Free Edition users have access to the workspace catalog and the `default` schema by default.
- You must have the following permissions in Unity Catalog:

  - `READ VOLUME` and `WRITE VOLUME` for the volume used for this tutorial
  - `USE SCHEMA` for the schema used for this tutorial
  - `USE CATALOG` for the catalog used for this tutorial

  To set these permissions, see your Azure Databricks administrator or [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). Free Edition users have these privileges on the workspace catalog and `default` schema by default.

Tip

For a completed notebook for this article, see [DataFrame tutorial notebooks](#notebook).
