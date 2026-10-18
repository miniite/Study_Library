---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/14_Other_objects_PlanNotIncrementaliz"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - PlanNotIncrementalizableSubType object

[← Other objects - PlanNotDeterministicSubType object](<13_Other_objects_PlanNotDeterministic.md>) · [Other objects - TableInformation object →](<15_Other_objects_TableInformation_obj.md>) · section 14/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An enum of reasons an update plan might not be incrementalizable.

| Value | Description |
| --- | --- |
| `OPERATOR_NOT_SUPPORTED` | Fully refresh because the query plan includes an unsupported operator. The `operator_name` property provides the name of the unsupported operator. |
| `AGGREGATE_NOT_TOP_NODE` | Fully refresh because an aggregate (`GROUP BY`) operator is not at the top level of the query plan. Incremental maintenance supports aggregates only at the top level. Consider defining two materialized views to separate the aggregation. |
| `AGGREGATE_WITH_DISTINCT` | Fully refresh because the aggregation includes a `DISTINCT` clause, which is not supported for incremental updates. |
| `AGGREGATE_WITH_UNSUPPORTED_EXPRESSION` | Fully refresh because the aggregation includes unsupported expressions. The `expression_name` property indicates the problematic expression. |
| `SUBQUERY_EXPRESSION` | Fully refresh because the materialized view definition includes a subquery expression, which is not supported. |
| `WINDOW_FUNCTION_NOT_TOP_LEVEL` | Fully refresh because a window function is not at the top level of the query plan. |
| `WINDOW_FUNCTION_WITHOUT_PARTITION_BY` | Fully refresh because a window function is defined without a `PARTITION BY` clause. |
