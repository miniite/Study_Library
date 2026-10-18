---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/limits/03_Monitoring_and_troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs limits and quotas - Monitoring and troubleshooting

[← Best practices for managing TPM rate limits](<02_Best_practices_for_managing_TPM_ra.md>) · [Provisioned throughput limits →](<04_Provisioned_throughput_limits.md>) · section 3/5 of [Foundation Model APIs limits and quotas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about limits and quotas for Databricks Foundation Model APIs workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor your token usage patterns to optimize performance:

```python
# Example: Log token usage for monitoring
import logging

logger = logging.getLogger(__name__)

def log_token_usage(response):
    usage = response.usage
    logger.info(f"Input tokens: {usage.prompt_tokens}")
    logger.info(f"Output tokens: {usage.completion_tokens}")
    logger.info(f"Total tokens: {usage.total_tokens}")

    # Alert if approaching limits
    if usage.prompt_tokens > ITPM_LIMIT * 0.8:
        logger.warning("Approaching ITPM limit")
    if usage.completion_tokens > OTPM_LIMIT * 0.8:
        logger.warning("Approaching OTPM limit")
```

### Handle rate limit errors

When you exceed rate limits, the API returns a `429 Too Many Requests` error:

```json
{
  "error": {
    "message": "Rate limit exceeded: ITPM limit of 1,000,000 tokens reached",
    "type": "rate_limit_exceeded",
    "code": 429,
    "limit_type": "input_tokens_per_minute",
    "limit": 1000000,
    "current": 1000150,
    "retry_after": 15
  }
}
```

The error response includes:

- `limit_type`: Which specific limit was exceeded (ITPM, OTPM, QPS, or QPH)
- `limit`: The configured limit value
- `current`: Your current usage
- `retry_after`: Suggested wait time in seconds

### Handle service capacity errors

A `429 Too Many Requests` error means your workload exceeded a rate limit under your control. A `503 Service Unavailable` error is different: it means Foundation Model APIs are temporarily at capacity and could not serve your request. A 503 does not count against or indicate that you reached your own rate limits.

Treat 503 responses as transient and retry with exponential backoff, following the same pattern as in [Step 2. Implement retry logic](#step-2-implement-retry-logic). For production workloads that need consistent capacity, use provisioned throughput, which provides dedicated capacity instead of shared pay-per-token capacity. See documentation on [reserved provisioned throughput](<../reserved_provisioned_throughput/_index.md>) and [on-demand provisioned throughput](<../deploy_prov_throughput_foundation_model_apis.md>) for supported foundation models.

### Common issues and solutions

| Issue | Solution |
| --- | --- |
| Frequent 429 errors | Implement exponential backoff, reduce request rate, and request higher rate limits |
| ITPM limit reached | Optimize prompt length |
| OTPM limit reached | Use `max_tokens` to limit response length |
| QPH limit reached | Distribute requests more evenly over time |
| 503 Service Unavailable | Retry with exponential backoff; for consistent production capacity, use provisioned throughput |
