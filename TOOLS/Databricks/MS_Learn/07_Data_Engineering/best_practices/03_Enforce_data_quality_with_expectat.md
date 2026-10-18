---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/03_Enforce_data_quality_with_expectat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Enforce data quality with expectations

[← Use declarative CDC instead of imperative MERGE](<02_Use_declarative_CDC_instead_of_imp.md>) · [Parameterize your pipelines →](<04_Parameterize_your_pipelines.md>) · section 3/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Expectations are true/false SQL expressions applied to every row passing through a dataset. When a row fails the condition, the pipeline responds according to the violation policy you've configured. Expectations emit metrics to the pipeline event log regardless of the policy, so you can track data quality trends over time.

### Choose a violation policy

Three violation policies are available. Pick the one that matches your tolerance for bad data:

- **warn** (default): Records that are not valid are written to the target table and flagged in metrics. Use this policy when you need to capture all data but want visibility into quality issues.
- **drop**: Records that are not valid are discarded before writing. Use this when bad rows are expected and shouldn't propagate downstream.
- **fail**: The pipeline update stops on the first invalid record. Use this for critical data where any bad record indicates a serious upstream problem.

The following examples show each policy applied to a streaming table:

#### SQL

```sql
-- Warn: write invalid records but track them in metrics
CREATE OR REFRESH STREAMING TABLE orders_raw (
  CONSTRAINT valid_order_id EXPECT (order_id IS NOT NULL)
) AS SELECT * FROM STREAM read_files("/volumes/raw/orders", format => "json");

-- Drop: discard invalid records before writing
CREATE OR REFRESH STREAMING TABLE orders_clean (
  CONSTRAINT non_negative_amount EXPECT (amount >= 0) ON VIOLATION DROP ROW
) AS SELECT * FROM STREAM(orders_raw);

-- Fail: stop the pipeline on any invalid record
CREATE OR REFRESH STREAMING TABLE orders_critical (
  CONSTRAINT required_customer_id EXPECT (customer_id IS NOT NULL) ON VIOLATION FAIL UPDATE
) AS SELECT * FROM STREAM(orders_clean);
```

#### Python

```python
from pyspark import pipelines as dp

# Warn: write invalid records but track them in metrics
@dp.table
@dp.expect("valid_order_id", "order_id IS NOT NULL")
def orders_raw():
    return spark.readStream.format("cloudFiles") \
        .option("cloudFiles.format", "json") \
        .load("/volumes/raw/orders")

# Drop: discard invalid records before writing
@dp.table
@dp.expect_or_drop("non_negative_amount", "amount >= 0")
def orders_clean():
    return spark.readStream.table("orders_raw")

# Fail: stop the pipeline on any invalid record
@dp.table
@dp.expect_or_fail("required_customer_id", "customer_id IS NOT NULL")
def orders_critical():
    return spark.readStream.table("orders_clean")
```

### Quarantine invalid records

When you want to preserve dropped records for investigation rather than silently discarding them, use a quarantine pattern. Route rows that fail validation to a separate streaming table by using two flows: one that drops invalid rows from the main table and a second that writes only the invalid rows to a quarantine table. This lets you investigate, fix, and reprocess bad data without contaminating your clean dataset.

For a detailed example of the quarantine pattern, see [Expectation recommendations and advanced patterns](<../expectation_patterns/_index.md>).

For more information about expectations, see [Manage data quality with pipeline expectations](<../expectations/_index.md>).
