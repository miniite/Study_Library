---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/09_Other_objects_IncrementalizationIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - IncrementalizationIssue object

[← Other objects - FlowMetrics object](<08_Other_objects_FlowMetrics_object.md>) · [Other objects - IssueType object →](<10_Other_objects_IssueType_object.md>) · section 9/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Represents issues with incrementalization that could cause a full refresh when planning an update.

| Field | Description |
| --- | --- |
| `issue_type` | An issue type that could prevent a materialized view or REPLACE WHERE flow from incrementalizing. For details, see [Issue Type](#issuetype). |
| `prevent_incrementalization` | Whether this issue prevented the incrementalization from happening. |
| `table_information` | Table information associated with issues like `CDF_UNAVAILABLE`, `INPUT_NOT_IN_DELTA`, `DATA_FILE_MISSING`. |
| `operator_name` | Plan-related information. Set for issues when the issue type is either `PLAN_NOT_DETERMINISTIC` or `PLAN_NOT_INCREMENTALIZABLE` to the operator or expression that causes the non-determinism or non-incrementalizability. |
| `expression_name` | The expression name. |
| `join_type` | Auxiliary information when the operator is a join. For example, `JOIN_TYPE_LEFT_OUTER` or `JOIN_TYPE_INNER`. |
| `plan_not_incrementalizable_sub_type` | Detailed category when the issue type is `PLAN_NOT_INCREMENTALIZABLE`. For details, see [PlanNotIncrementalizableSubType object](#plannotincrementalizablesubtype). |
| `plan_not_deterministic_sub_type` | Detailed category when the issue type is `PLAN_NOT_DETERMINISTIC`. For details, see [PlanNotDeterministicSubType object](#plannotdeterministicsubtype). |
| `fingerprint_diff_before` | The diff from the fingerprint before. |
| `fingerprint_diff_current` | The diff from the current fingerprint. |
| `cost_model_rejection_subtype` | Detailed category when the issue type is `INCREMENTAL_PLAN_REJECTED_BY_COST_MODEL`. For details, see [CostModelRejectionSubType object](#costmodelrejectionsubtype). |
