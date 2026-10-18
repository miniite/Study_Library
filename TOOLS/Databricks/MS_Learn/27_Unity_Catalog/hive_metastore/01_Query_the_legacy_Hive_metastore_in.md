---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore/01_Query_the_legacy_Hive_metastore_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog - Query the legacy Hive metastore in Unity Catalog

[← overview](<_index.md>) · [Access control in Unity Catalog compared to the legacy Hive metastore →](<02_Access_control_in_Unity_Catalog_co.md>) · section 1/5 of [Work with the legacy Hive metastore alongside Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Unity Catalog metastore is additive, meaning it can be used with the per-workspace Hive metastore in Azure Databricks. The Hive metastore appears as a top-level catalog called `hive_metastore` in the three-level namespace.

For example, you can refer to a table called `sales_raw` in the `sales` schema in the legacy Hive metastore by using the following notation:

### SQL

```sql
SELECT * from hive_metastore.sales.sales_raw;
```

### Python

```python
display(spark.table("hive_metastore.sales.sales_raw"))
```

### R

```r
library(SparkR)

display(tableToDF("hive_metastore.sales.sales_raw"))
```

### Scala

```scala
display(spark.table("hive_metastore.sales.sales_raw"))
```

You can also specify the catalog and schema with a `USE` statement:

### SQL

```sql
USE hive_metastore.sales;
SELECT * from sales_raw;
```

### Python

```python
spark.sql("USE hive_metastore.sales")
display(spark.table("sales_raw"))
```

### R

```r
library(SparkR)

sql("USE hive_metastore.sales")
display(tableToDF("sales_raw"))
```

### Scala

```scala
spark.sql("USE hive_metastore.sales")
display(spark.table("sales_raw"))
```
