---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/production_optimization/01_When_to_optimize_your_endpoint_Inf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize Model Serving endpoints for production - When to optimize your endpoint + Infrastructure optimizations

[← overview](<_index.md>) · [Measure and improve performance →](<02_Measure_and_improve_performance.md>) · section 1/3 of [Optimize Model Serving endpoints for production](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Optimize Model Serving endpoints for production workloads with high throughput and low latency requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/production-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to optimize your endpoint

Consider optimizing your Model Serving endpoint when you encounter any of the following scenarios:

- **High query volume**: Your application sends more than 50k queries per second (QPS) to a single endpoint
- **Latency requirements**: Your application requires sub-100ms response times
- **Scaling bottlenecks**: Endpoints experience queuing or return HTTP 429 errors during traffic spikes
- **Cost optimization**: You want to reduce serving costs while maintaining performance targets
- **Production preparation**: You're preparing to move from development to production workloads

Infrastructure optimizations improve network routing, scaling behavior, and compute capacity.

### Route optimization

[Route optimization](<../route_optimization.md>) provides the most significant infrastructure improvement for high-throughput workloads. When you enable route optimization on an endpoint, Databricks Model Serving improves the network path for inference requests, resulting in faster, more direct communication between clients and models.

**Performance benefits:**

| Feature | Standard endpoint limit | Route optimized endpoint limit |
| --- | --- | --- |
| Queries per second (QPS) per workspace | 200 | 50,000+ (contact Databricks for higher limits) |
| Client concurrency per workspace | 192-1024 (varies by region) | No explicit limit (limited by provisioned concurrency) |
| Endpoint provisioned concurrency per served entity | 1,024 | 1,024 (contact Databricks for higher limits) |

**When to use route optimization:**

- Workloads requiring more than 200 QPS
- Applications with strict latency requirements (sub-50ms overhead)
- Production deployments serving multiple concurrent users

Important

Route optimization is only available for custom model serving endpoints. Foundation Model APIs and external models do not support route optimization. OAuth tokens are required for authentication; personal access tokens are not supported.

See [Route optimization on serving endpoints](<../route_optimization.md>) for setup instructions and [Query route-optimized serving endpoints](<../query_route_optimization/_index.md>) for querying details.

### Provisioned concurrency

Provisioned concurrency controls how many simultaneous requests your endpoint can process. Configure provisioned concurrency based on your expected QPS and latency requirements.

**Configuration guidelines:**

- **Minimum concurrency**: Set high enough to handle baseline traffic without queuing
- **Maximum concurrency**: Set high enough to accommodate traffic spikes while controlling costs
- **Autoscaling**: Enable autoscaling to dynamically adjust capacity based on demand

**Calculate required concurrency:**

```
Required Concurrency = Target QPS × Average Latency (seconds)
```

For example, if your target is 100 QPS with 200ms average latency:

```
Required Concurrency = 100 × 0.2 = 20
```

Use [load testing](<../what_is_load_test.md>) to measure actual latency and determine optimal concurrency settings.

### Instance types

Choose instance types based on your model's compute requirements:

| Instance type | Best for | Trade-offs |
| --- | --- | --- |
| CPU (Small, Medium, Large) | Lightweight models, simple inference logic | Lower cost, slower for compute-intensive models |
| GPU (Small, Medium, Large) | Large models, complex computations, image/video processing | Higher cost, optimal performance for deep learning |

Tip

Start with CPU instances for development and testing. Switch to GPU instances only if you observe high inference latency or your model requires specialized compute (such as deep learning operations).

## Model optimizations

Model optimizations improve inference speed and resource efficiency.

### Model size and complexity

Model Size and Complexity: Smaller, less complex models generally lead to faster inference times and higher QPS. Consider techniques like model quantization or pruning if your model is large.

### Batching

If your application can send multiple requests in a single call, enable batching at the client side. This can significantly reduce the overhead per prediction.

### Pre-processing and post-processing optimization

Offload complex pre-processing and post-processing from serving endpoints to reduce load on inference infrastructure.

## Client-side optimizations

Client-side optimizations improve how applications interact with serving endpoints.

### Connection pooling

Connection pooling reuses existing connections instead of creating new connections for each request, significantly reducing overhead.

- Use the Databricks SDK, which automatically implements connection pooling best practices
- If using custom clients, implement connection pooling yourself.

### Error handling and retry strategies

Implement robust error handling to gracefully handle temporary failures, especially during autoscaling events or network disruptions.

### Payload size optimization

Minimize request and response payload sizes to reduce network transfer time and improve throughput.
