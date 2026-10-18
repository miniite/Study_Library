---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/07_Step_6_Interpret_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 6. Interpret results

[← Step 5. Run the load test](<06_Step_5_Run_the_load_test.md>) · [Identify the embedding model bottleneck →](<08_Identify_the_embedding_model_bottl.md>) · section 7/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows targets for good performance:

| Metric | Target | Comment |
| --- | --- | --- |
| P95 latency | < 500ms | Most queries are fast |
| P99 latency | < 1s | Reasonable performance on long-tail queries |
| Success rate | > 99.5% | Low failure rate |
| Latency over time | Stable | No degradation observed during test |
| Queries per second | Meets target | Endpoint can handle expected traffic |

The following results indicate poor performance:

- P95 > 1s. Indicates queries are too slow for real-time use.
- P99 > 3s. Latency on long-tail queries will hurt user experience.
- Success rate < 99%. Too many failures.
- Increasing latency. Indicates resource exhaustion or memory leak.
- Rate limiting errors (429). Indicates that higher endpoint capacity is required.

### Tradeoff between RPS and latency

The maximum RPS is not the optimal point for production throughput. Latency increases non-linearly as you approach maximum throughput. Operating at maximum RPS often results in 2-5x higher latency compared to operating at 60-70% of maximum capacity.

The following example shows how to analyze the results to find the optimal operating point.

- The maximum RPS is 480 at 150 concurrent clients.
- The optimal operating point is 310 RPS at 50 concurrent clients (65% capacity).
- The latency penalty at max: P95 is 4.3x higher (1.5s vs. 350ms)
- In this example, the recommendation is to size the endpoint for 480 RPS capacity and operate at ~310 RPS.

| Concurrency | P50 | P95 | P99 | RPS | Success | Capacity |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 80ms | 120ms | 150ms | 45 | 100% | 10% |
| 10 | 85ms | 140ms | 180ms | 88 | 100% | 20% |
| 20 | 95ms | 180ms | 250ms | 165 | 99.8% | 35% |
| 50 | 150ms | 350ms | 500ms | 310 | 99.2% | 65% ← Sweet spot |
| 100 | 250ms | 800ms | 1.2s | 420 | 97.5% | 90% ⚠️ Approaching max |
| 150 | 450ms | 1.5s | 2.5s | 480 | 95.0% | 100% ❌ Maximum RPS |

Operating at the maximum RPS can lead to the following issues:

- Latency degradation. In the example, P95 is 350ms at 65% capacity but is 1.5s at 100% capacity.
- No room to accommodate traffic bursts or spikes. At 100% capacity, any spike causes a timeout. At 65% capacity, a 50% spike in traffic can be handled without a problem.
- Increased error rates. In the example, the success rate is 99.2% at 65% capacity but 95.0% (a 5% failure rate) at 100% capacity.
- Risk of resource exhaustion. At maximum load, queues increase, memory pressure increases, connection pools start to saturate, and the recovery time after incidents increases.

The following table shows recommended operating points for different use cases.

| Use case | Target capacity | Rationale |
| --- | --- | --- |
| Latency-sensitive (search, chat) | 50-60% of max | Prioritize low P95/P99 latency |
| Balanced (recommendations) | 60-70% of max | Good balance of cost and latency |
| Cost-optimized (batch jobs) | 70-80% of max | Acceptable higher latency |
| Not recommended | > 85% of max | Latency spikes, no burst capacity |

### Helper functions for calculating operating point and endpoint size

#### Find the optimal point

The following code plots QPS vs P95 latency. In the plot, look for the point where the curve starts to bend sharply upward. This is the optimal operating point.

```python
import matplotlib.pyplot as plt

# Plot QPS vs. P95 latency
qps_values = [45, 88, 165, 310, 420, 480]
p95_latency = [120, 140, 180, 350, 800, 1500]

plt.plot(qps_values, p95_latency, marker='o')
plt.axvline(x=310, color='green', linestyle='--', label='Optimal (65% capacity)')
plt.axvline(x=480, color='red', linestyle='--', label='Maximum (100% capacity)')
plt.xlabel('Queries Per Second (QPS)')
plt.ylabel('P95 Latency (ms)')
plt.title('QPS vs. Latency: Finding the Sweet Spot')
plt.legend()
plt.grid(True)
plt.show()
```

#### Size recommendation formula

```python
def calculate_endpoint_size(target_qps, optimal_capacity_percent=0.65):
    """
    Calculate required endpoint capacity

    Args:
        target_qps: Your expected peak production QPS
        optimal_capacity_percent: Target utilization (default 65%)

    Returns:
        Required maximum endpoint QPS
    """
    required_max_qps = target_qps / optimal_capacity_percent

    # Add 20% safety margin for unexpected bursts
    recommended_max_qps = required_max_qps * 1.2

    return {
        "target_production_qps": target_qps,
        "operate_at_capacity": f"{optimal_capacity_percent*100:.0f}%",
        "required_max_qps": required_max_qps,
        "recommended_max_qps": recommended_max_qps,
        "burst_capacity": f"{(1 - optimal_capacity_percent)*100:.0f}% headroom"
    }

# Example
result = calculate_endpoint_size(target_qps=200)
print(f"Target production QPS: {result['target_production_qps']}")
print(f"Size endpoint for: {result['recommended_max_qps']:.0f} QPS")
print(f"Operate at: {result['operate_at_capacity']}")
print(f"Available burst capacity: {result['burst_capacity']}")

# Output:
# Target production QPS: 200
# Size endpoint for: 369 QPS
# Operate at: 65%
# Available burst capacity: 35% headroom
```
