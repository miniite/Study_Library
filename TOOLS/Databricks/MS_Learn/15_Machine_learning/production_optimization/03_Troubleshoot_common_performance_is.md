---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/production_optimization/03_Troubleshoot_common_performance_is"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize Model Serving endpoints for production - Troubleshoot common performance issues

[← Measure and improve performance](<02_Measure_and_improve_performance.md>) · [overview ↑](<_index.md>) · section 3/3 of [Optimize Model Serving endpoints for production](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Optimize Model Serving endpoints for production workloads with high throughput and low latency requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Queuing

Model Serving supports autoscaling to adjust capacity based on traffic patterns. However, sudden traffic surges can cause queuing because autoscaling requires time to detect increased load and provision additional capacity. During this period, incoming requests may temporarily exceed available capacity, causing requests to queue.

Queuing occurs when the request rate or concurrency surpasses the endpoint's current processing capacity. This typically happens during sharp traffic spikes, workload bursts, or when the endpoint has insufficient provisioned concurrency. Model Serving endpoints allow temporary queuing to handle bursts, but beyond a defined threshold, the endpoint returns HTTP 429 (Too Many Requests) errors to protect system stability.

Queuing increases latency because queued requests wait before being processed. To minimize queuing:

- Set minimum provisioned concurrency high enough to handle baseline traffic plus typical bursts
- Enable route optimization for higher capacity limits
- Implement retry logic with exponential backoff in your client applications

### External API bottlenecks

Models often call external APIs for data enrichment, feature retrieval, or other tasks during inference. These external dependencies can become performance bottlenecks:

- **Latency**: Measure the response time of each external API call. High latency in these calls directly increases overall serving latency and reduces throughput.
- **Throughput limits**: External APIs may impose rate limits or capacity constraints. Exceeding these limits can cause throttling, errors, and performance degradation.
- **Error rates**: Frequent errors from external APIs can trigger retries and increase load on your serving endpoint.
- **Caching**: Implement caching for frequently accessed data from external APIs to reduce the number of calls and improve response times.

Monitor these factors to identify bottlenecks and implement targeted optimizations for high-throughput workloads.

## Additional resources

- [Route optimization on serving endpoints](<../route_optimization.md>)
- [Load testing for serving endpoints](<../what_is_load_test.md>)
