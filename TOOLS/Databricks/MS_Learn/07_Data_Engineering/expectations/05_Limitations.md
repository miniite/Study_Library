---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectations/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data quality with pipeline expectations - Limitations

[← Manage multiple expectations](<04_Manage_multiple_expectations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage data quality with pipeline expectations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Expectations in Lakeflow pipelines apply SQL constraints that validate data as it flows through a pipeline, and can warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Because only streaming tables, materialized views, and temporary views support expectations, data quality metrics are supported only for these object types.
- Data quality metrics are not available when:
  - No expectations are defined on a query.
  - A flow uses an operator that does not support expectations.
  - The flow type, such as [sinks](<../sinks.md>), does not support expectations.
  - There are no updates to the associated streaming table or materialized view for a given flow run.
  - The pipeline configuration does not include the necessary settings for capturing metrics, such as `pipelines.metrics.flowTimeReporter.enabled`.
- For some cases, a `COMPLETED` flow might not contain metrics. Instead, metrics are reported in each micro-batch in a `flow_progress` event with the status `RUNNING`.
- Because views are only calculated when queried, data quality metrics might not be available for a defined view. Alternatively, a view that is queried in multiple downstream datasets might have multiple sets of data quality metrics.
- Expectations are not supported with `AUTO CDC FROM SNAPSHOT`.
