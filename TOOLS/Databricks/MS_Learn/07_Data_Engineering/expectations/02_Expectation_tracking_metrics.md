---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectations/02_Expectation_tracking_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data quality with pipeline expectations - Expectation tracking metrics

[← What are expectations?](<01_What_are_expectations.md>) · [Fail on invalid records →](<03_Fail_on_invalid_records.md>) · section 2/5 of [Manage data quality with pipeline expectations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Expectations in Lakeflow pipelines apply SQL constraints that validate data as it flows through a pipeline, and can warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see tracking metrics for `warn` or `drop` actions from the pipeline UI. Because `fail` causes the update to fail when an invalid record is detected, metrics are not recorded.

Note

For streaming tables and materialized views backed by a standalone pipeline created in Databricks SQL, the **Data quality** tab in the pipeline UI is not available. Query the event log to view expectation metrics. See [Query data quality or expectations metrics](<../monitor_event_logs/_index.md>).

To view expectation metrics, complete the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Click the **Name** of your pipeline.
3. Click a dataset with an expectation defined.
4. Select the **Data quality** tab in the right sidebar.

You can view data quality metrics by querying the Lakeflow pipeline event log. See [Query data quality or expectations metrics](<../monitor_event_logs/_index.md>).

## Retain invalid records

Retaining invalid records is the default behavior for expectations. Use the `expect` operator when you want to keep records that violate the expectation but collect metrics on how many records pass or fail a constraint. Records that violate the expectation are added to the target dataset along with valid records:

### Python

```python
@dp.expect("valid timestamp", "timestamp > '2012-01-01'")
```

### SQL

```sql
CONSTRAINT valid_timestamp EXPECT (timestamp > '2012-01-01')
```

## Drop invalid records

Use the `expect_or_drop` operator to prevent further processing of invalid records. Records that violate the expectation are dropped from the target dataset:

### Python

```python
@dp.expect_or_drop("valid_current_page", "current_page_id IS NOT NULL AND current_page_title IS NOT NULL")
```

### SQL

```sql
CONSTRAINT valid_current_page EXPECT (current_page_id IS NOT NULL and current_page_title IS NOT NULL) ON VIOLATION DROP ROW
```
