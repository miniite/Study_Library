---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_store/03_Supported_data_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Feature Store - Supported data types

[← Tutorials](<02_Tutorials.md>) · [overview ↑](<_index.md>) · section 3/3 of [Databricks Feature Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Databricks Feature Store is a central registry for ML features in Unity Catalog, providing governance, lineage, point-in-time joins, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Feature Store and legacy Workspace Feature Store support the following [PySpark data types](https://spark.apache.org/docs/latest/sql-ref-datatypes.html):

- `IntegerType`
- `FloatType`
- `BooleanType`
- `StringType`
- `DoubleType`
- `LongType`
- `TimestampType`
- `DateType`
- `ShortType`
- `ArrayType`
- `BinaryType` [1]
- `DecimalType` [1]
- `MapType` [1]
- `StructType` [2]

[1] `BinaryType`, `DecimalType`, and `MapType` are supported in all versions of Feature Engineering in Unity Catalog and in Workspace Feature Store v0.3.5 or above.
[2] `StructType` is supported in Feature Engineering v0.6.0 or above.

The data types listed above support feature types that are common in machine learning applications. For example:

- You can store dense vectors, tensors, and embeddings as `ArrayType`.
- You can store sparse vectors, tensors, and embeddings as `MapType`.
- You can store text as `StringType`.

When published to online stores, `ArrayType` and `MapType` features are stored in JSON format.

The Feature Store UI displays metadata on feature data types:

![Complex data types example](<../../_media/complex_data_type_example_77b2b9_fbfa8e.png>)

## More information

For more information on best practices, download [The Comprehensive Guide to Feature Stores](https://www.databricks.com/p/ebook/the-comprehensive-guide-to-feature-stores).
