---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how to configure endpoint telemetry to persist OpenTelemetry logs, traces, and metrics from your [custom model serving endpoints](<../custom_models/_index.md>) to Unity Catalog tables. Use the persisted telemetry data to perform root cause analysis, monitor endpoint health, and meet compliance requirements with standard SQL queries.

## Sections (read in order)

1. [Requirements + Step 1: Instrument your model code](<01_Requirements_Step_1_Instrument_you.md>)
2. [Step 2: Prepare the Unity Catalog destination](<02_Step_2_Prepare_the_Unity_Catalog_d.md>)
3. [Step 3: Enable endpoint telemetry](<03_Step_3_Enable_endpoint_telemetry.md>)
4. [Step 4: Verify and query telemetry data](<04_Step_4_Verify_and_query_telemetry.md>)
5. [Limitations](<05_Limitations.md>)
