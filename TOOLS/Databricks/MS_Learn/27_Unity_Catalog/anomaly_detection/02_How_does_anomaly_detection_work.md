---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/02_How_does_anomaly_detection_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - How does anomaly detection work?

[← What is anomaly detection?](<01_What_is_anomaly_detection.md>) · [Enable anomaly detection →](<03_Enable_anomaly_detection.md>) · section 2/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks creates a background job that monitors tables for *freshness* and *completeness*.

**Freshness** refers to how recently a table has been updated. Data quality monitoring analyzes the history of commits to a table and builds a per-table model to predict the time of the next commit. If a commit is unusually late, the table is marked as stale.

**Completeness** refers to the number of rows expected to be written to the table in the last 24 hours. Data quality monitoring analyzes the historical row count, and based on this data, predicts a range of expected number of rows. If the number of rows committed over the last 24 hours is less than the lower bound of this range, a table is marked as incomplete.

Azure Databricks uses intelligent scanning to automate table scan frequencies. Intelligent scanning prioritizes high-impact tables as determined by popularity and downstream usage, and reduces frequency for less critical tables. To manually exclude tables, use the Create a Monitor or Update a Monitor API and specify the excluded tables in the `excluded_table_full_names` parameter. For more information, see the [API documentation](https://docs.databricks.com/api/workspace/dataquality/createmonitor#anomaly_detection_config-excluded_table_full_names).

Anomaly detection **does not** modify any tables it monitors, nor does it add overhead to any jobs that populate these tables.

Note

Event freshness, which is based on event time columns and ingestion latency, was available only to users of the data quality monitoring beta version. In the current version, event freshness is not supported.

### Percent null for completeness

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**Percent null** adds additional quality details to *completeness*. Percent null is the percentage of rows written to the table in the last 24 hours expected to have null values for a given column. Data quality monitoring analyzes the historical trend for each column, and based on this data, predicts a range. If the percent null for a column over the last 24 hours is higher than the upper bound of this range, a table is marked as incomplete.

### Completeness slicing

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**Completeness slicing** adds *completeness* checks for groups within a table, alongside the existing table-level check. Anomaly detection groups a table by a specified column and evaluates completeness separately for each of the column's distinct values. For example, slicing by a `region` column produces a separate completeness result for each region, such as `AMER`, `APAC`, and `EMEA`. If any slice is incomplete, the table is marked unhealthy.

A schema can have up to three slice columns, each sliced independently (not combined into one grouping). You [configure](#configure-slicing) slicing when you enable anomaly detection on a schema, and it applies to every table in the schema.

Note

Anomaly detection evaluates completeness for a slice column only when the column has 50 or fewer distinct values. If a column has more than 50 distinct values, or a table does not contain the column, that table is monitored as a whole.

## Cost

Anomaly detection runs on [serverless compute](<../../18_Compute/serverless.md>) and is billed as serverless DBUs under the `DATA_QUALITY_MONITORING` billing product. Cost scales with the number and size of the tables monitored in a schema. Intelligent scanning helps control cost by prioritizing important tables and skipping low-impact ones.

To view and track anomaly detection expenses, see [Anomaly detection expenses](<../expense.md#anomaly-detection-expenses>).
