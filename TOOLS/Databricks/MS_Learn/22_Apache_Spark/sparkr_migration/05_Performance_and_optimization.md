---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/sparkr_migration/05_Performance_and_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from SparkR to sparklyr - Performance and optimization

[← Machine learning](<04_Machine_learning.md>) · [overview ↑](<_index.md>) · section 5/5 of [Migrate from SparkR to sparklyr](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Migrate from SparkR to sparklyr in Azure Databricks following SparkR deprecation in Spark 4.0, with function mappings and code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration](https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Collecting

Both SparkR and sparklyr use `collect()` to convert Spark DataFrames to R data frames. Only collect small amounts of data back to R data frames, or the Spark driver will run out of memory.

To prevent out of memory errors, SparkR has built-in optimizations in Databricks Runtime that help collect data or execute user-defined functions.

To ensure optimal performance with sparklyr for collecting data and UDFs on Databricks Runtime versions below 14.3 LTS, load the `arrow` package:

```r
library(arrow)
```

### In-memory partitioning

#### SparkR

```r
# Repartition the SparkDataFrame based on 'cyl' column
repartition(mtcars_df, col = mtcars_df$cyl)

# Repartition the SparkDataFrame to number of partitions
repartition(mtcars_df, numPartitions = 10)

# Coalesce the DataFrame to number of partitions
coalesce(mtcars_df, numPartitions = 1)

# Get number of partitions
getNumPartitions(mtcars_df)
```

#### sparklyr

```r
# Repartition the tbl_spark based on 'cyl' column
sdf_repartition(mtcars_tbl, partition_by = "cyl")

# Repartition the tbl_spark to number of partitions
sdf_repartition(mtcars_tbl, partitions = 10)

# Coalesce the tbl_spark to number of partitions
sdf_coalesce(mtcars_tbl, partitions = 1)

# Get number of partitions
sdf_num_partitions(mtcars_tbl)
```

### Caching

#### SparkR

```r
# Cache the DataFrame in memory
cache(mtcars_df)
```

#### sparklyr

```r
# Cache the tbl_spark in memory
tbl_cache(sc, name = "mtcars_tmp")
```
