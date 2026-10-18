---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/04_Parameterize_your_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Parameterize your pipelines

[← Enforce data quality with expectations](<03_Enforce_data_quality_with_expectat.md>) · [Choose between triggered and continuous pipeline mode →](<05_Choose_between_triggered_and_conti.md>) · section 4/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines have default catalog and schema settings, so code that reads and writes within the same catalog and schema works across environments without any parameters. However, if your pipeline needs to reference a second catalog or schema (for example, reading from a shared source catalog that differs between development and production), avoid hardcoding those names directly in your source code. Instead, define them as pipeline configuration parameters (key-value pairs set in the pipeline settings) and reference them in your code. This lets a single codebase run correctly across environments by swapping the parameter values.

### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW transaction_summary AS
SELECT account_id, COUNT(txn_id) AS txn_count, SUM(amount) AS total_amount
FROM ${source_catalog}.sales.transactions
GROUP BY account_id;
```

### Python

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import count, sum

@dp.materialized_view
def transaction_summary():
    source_catalog = spark.conf.get("source_catalog")
    return spark.read.table(f"{source_catalog}.sales.transactions") \
        .groupBy("account_id") \
        .agg(
            count("txn_id").alias("txn_count"),
            sum("amount").alias("total_amount")
        )
```

For more information, see [Use parameters with pipelines](<../parameters/_index.md>).
