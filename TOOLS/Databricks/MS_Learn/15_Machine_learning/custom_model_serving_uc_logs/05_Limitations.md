---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog - Limitations

[← Step 4: Verify and query telemetry data](<04_Step_4_Verify_and_query_telemetry.md>) · [overview ↑](<_index.md>) · section 5/5 of [Persist custom model serving data to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limits apply to endpoint telemetry:

- Schema evolution on the target table is not supported.
- Only managed Delta tables are supported. External storage and default storage are not supported.
- The table location must be in the same region as your workspace.
- Only table names with ASCII letters, digits, and underscores are supported.
- Recreating a target table is not supported.
- Only single availability zone (single-az) durability is supported.
- Delivery is at-least-once. An acknowledgement from the server means the record is durable and in the Delta table.
- Records must be less than 10 MB each.
- Requests must be less than 30 MB each.
- Log lines must be less than 1 MB each.
- Telemetry latency degrades beyond 2500 QPS.
- Logs appear in the Unity Catalog table a few seconds after they are emitted.
