---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/06_Reference_parameters_using_the_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - Reference parameters using the configuration field

[← Caveats and known limitations](<05_Caveats_and_known_limitations.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Configuration** field on a pipeline accepts arbitrary key-value pairs that are exposed as Spark configuration values. This is the legacy parameterization mechanism and continues to work alongside pipeline parameters. Use it for Python source code and for keys that you want to read with `spark.conf.get()` rather than named parameter syntax.

The following example uses a `mypipeline.start_date` configuration value to limit a development pipeline to a subset of input data:

### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW customer_events
AS SELECT * FROM source_table WHERE date > '${mypipeline.start_date}';
```

### Python

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

@dp.table
def customer_events():
  start_date = spark.conf.get("mypipeline.start_date")
  return spark.read.table("source_table").where(col("date") > start_date)
```

You set Configuration values in the **Configuration** section of pipeline settings or in the `configuration` field of the pipeline JSON. Avoid keys that conflict with reserved pipeline or Apache Spark configuration values.

## Additional resources

- [Configure pipelines](<../configure_pipeline/_index.md>)
- [Pipeline task for jobs](<../pipeline/_index.md>)
- [Configure job parameters](<../job_parameters.md>)
- [Dynamic value references](<../dynamic_value_references/_index.md>)
