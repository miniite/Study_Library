---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/06_Use_liquid_clustering_for_data_lay"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Use liquid clustering for data layout

[← Choose between triggered and continuous pipeline mode](<05_Choose_between_triggered_and_conti.md>) · [Manage pipelines with CI/CD and Declarative Automation Bundles →](<07_Manage_pipelines_with_CI_CD_and_De.md>) · section 6/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Liquid clustering replaces static partitioning and `ZORDER` for optimizing data layout in Delta tables. Static partitioning requires you to select partition columns and reorganize data up front, which can cause data skew for unevenly distributed values. Liquid clustering is self-tuning, skew-resistant, and incremental, rewriting only the data that needs reorganization on each run.

Change clustering columns at any time without rewriting the full table as query patterns evolve.

Databricks recommends automatic liquid clustering, which lets Databricks select and maintain the optimal clustering columns based on your query workload. Enable it with `CLUSTER BY AUTO`:

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE events
CLUSTER BY AUTO
AS SELECT * FROM STREAM read_files("/volumes/raw/events", format => "parquet");
```

### Python

```python
from pyspark import pipelines as dp

@dp.table(cluster_by_auto=True)
def events():
    return spark.readStream.format("cloudFiles") \
        .option("cloudFiles.format", "parquet") \
        .load("/volumes/raw/events")
```

To choose the clustering columns yourself, specify them explicitly:

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE events
CLUSTER BY (event_date, region)
AS SELECT * FROM STREAM read_files("/volumes/raw/events", format => "parquet");
```

### Python

```python
from pyspark import pipelines as dp

@dp.table(cluster_by=["event_date", "region"])
def events():
    return spark.readStream.format("cloudFiles") \
        .option("cloudFiles.format", "parquet") \
        .load("/volumes/raw/events")
```

For more information, see [Streaming tables](<../streaming_tables.md>) and [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>).
