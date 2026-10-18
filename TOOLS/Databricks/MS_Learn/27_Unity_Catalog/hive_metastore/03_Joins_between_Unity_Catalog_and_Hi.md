---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore/03_Joins_between_Unity_Catalog_and_Hi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog - Joins between Unity Catalog and Hive metastore objects

[← Access control in Unity Catalog compared to the legacy Hive metastore](<02_Access_control_in_Unity_Catalog_co.md>) · [Default catalog →](<04_Default_catalog.md>) · section 3/5 of [Work with the legacy Hive metastore alongside Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By using three-level namespace notation, you can join data in a Unity Catalog metastore with data in the legacy Hive metastore.

Note

A join with data in the legacy Hive metastore will only work on the workspace where that data resides. Trying to run such a join in another workspace results in an error. Azure Databricks recommends that you [upgrade](<../migrate/_index.md>) legacy tables and views to Unity Catalog.

The following example joins results from the `sales_current` table in the legacy Hive metastore with the `sales_historical` table in the Unity Catalog metastore when the `order_id` fields are equal.

### SQL

```sql
SELECT * FROM hive_metastore.sales.sales_current
JOIN main.shared_sales.sales_historical
ON hive_metastore.sales.sales_current.order_id = main.shared_sales.sales_historical.order_id;
```

### Python

```python
dfCurrent = spark.table("hive_metastore.sales.sales_current")
dfHistorical = spark.table("main.shared_sales.sales_historical")

display(dfCurrent.join(
  other = dfHistorical,
  on = dfCurrent.order_id == dfHistorical.order_id
))
```

### R

```r
library(SparkR)

dfCurrent = tableToDF("hive_metastore.sales.sales_current")
dfHistorical = tableToDF("main.shared_sales.sales_historical")

display(join(
  x = dfCurrent,
  y = dfHistorical,
  joinExpr = dfCurrent$order_id == dfHistorical$order_id))
```

### Scala

```scala
val dfCurrent = spark.table("hive_metastore.sales.sales_current")
val dfHistorical = spark.table("main.shared_sales.sales_historical")

display(dfCurrent.join(
  right = dfHistorical,
  joinExprs = dfCurrent("order_id") === dfHistorical("order_id")
))
```
