---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/production_optimization/02_Measure_and_improve_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize Model Serving endpoints for production - Measure and improve performance

[← When to optimize your endpoint + Infrastructure optimizations](<01_When_to_optimize_your_endpoint_Inf.md>) · [Troubleshoot common performance issues →](<03_Troubleshoot_common_performance_is.md>) · section 2/3 of [Optimize Model Serving endpoints for production](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Optimize Model Serving endpoints for production workloads with high throughput and low latency requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Performance monitoring

Monitor endpoint performance using the tools provided by Model Serving:

| Metric | What it measures | Target | Action if exceeded |
| --- | --- | --- | --- |
| Latency (P50, P90, P99) | Response time for requests | Application-dependent (typically <100-500ms) | Check for queuing, optimize model or client |
| Throughput (QPS) | Requests completed per second | Workload-dependent | Enable route optimization, increase provisioned concurrency |
| Error rate | Percentage of failed requests | <1% | Review service logs, check for capacity issues |
| Queue depth | Requests waiting for processing | 0 (no queuing) | Increase provisioned concurrency or enable autoscaling |
| CPU/Memory usage | Resource utilization | <80% | Scale up instance type or increase concurrency |

See [Monitor model quality and endpoint health](<../monitor_diagnose_endpoints.md>) for detailed monitoring guidance and [Track and export serving endpoint health metrics to Prometheus and Datadog](<../metrics_export_serving_endpoint/_index.md>) for exporting metrics to observability tools.

### Load testing

Load testing measures endpoint performance under realistic traffic conditions and helps you:

- Determine optimal provisioned concurrency settings
- Identify performance bottlenecks
- Validate latency and throughput requirements
- Understand the relationship between client concurrency and server concurrency

See [Load testing for serving endpoints](<../what_is_load_test.md>).
