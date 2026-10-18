---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/metrics_export_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and export serving endpoint health metrics to Prometheus and Datadog

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up metric collection for your Model Serving endpoints with the metrics export API and common monitoring systems, Prometheus and Datadog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an overview of serving endpoint health metrics and shows how to use the metrics export API to export endpoint metrics to [Prometheus](https://prometheus.io/docs/introduction/overview/) and [Datadog](https://docs.datadoghq.com/api/latest/).

Endpoint health metrics measures infrastructure and metrics such as latency, request rate, error rate, CPU usage, memory usage, etc. This tells you how your serving infrastructure is behaving.

## Sections (read in order)

1. [Requirements + Serving endpoint metrics definitions](<01_Requirements_Serving_endpoint_metr.md>)
2. [Prometheus integration](<02_Prometheus_integration.md>)
3. [Datadog integration](<03_Datadog_integration.md>)
