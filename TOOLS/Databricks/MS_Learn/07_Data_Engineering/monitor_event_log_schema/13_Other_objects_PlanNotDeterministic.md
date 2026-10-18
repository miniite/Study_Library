---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/13_Other_objects_PlanNotDeterministic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - PlanNotDeterministicSubType object

[← Other objects - Origin object](<12_Other_objects_Origin_object.md>) · [Other objects - PlanNotIncrementalizableSubType object →](<14_Other_objects_PlanNotIncrementaliz.md>) · section 13/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An enum of non-deterministic cases for a `planning_information` event.

| Value | Description |
| --- | --- |
| `STREAMING_SOURCE` | Fully refresh because the materialized view definition includes a streaming source, which is not supported. |
| `USER_DEFINED_FUNCTION` | Fully refresh because the materialized view includes an unsupported user-defined function. Only deterministic Python UDFs are supported. Other UDFs might prevent incremental updates. |
| `TIME_FUNCTION` | Fully refresh because the materialized view includes a time-based function such as `CURRENT_DATE` or `CURRENT_TIMESTAMP`. The `expression_name` property provides the name of the unsupported function. |
| `NON_DETERMINISTIC_EXPRESSION` | Fully refresh because the query includes a non-deterministic expression such as `RANDOM()`. The `expression_name` property indicates the non-deterministic function that prevents incremental maintenance. |
