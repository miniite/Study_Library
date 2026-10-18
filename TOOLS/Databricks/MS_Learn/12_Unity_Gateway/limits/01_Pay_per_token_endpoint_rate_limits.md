---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/limits/01_Pay_per_token_endpoint_rate_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs limits and quotas - Pay-per-token endpoint rate limits

[← overview](<_index.md>) · [Best practices for managing TPM rate limits →](<02_Best_practices_for_managing_TPM_ra.md>) · section 1/5 of [Foundation Model APIs limits and quotas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about limits and quotas for Databricks Foundation Model APIs workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pay-per-token endpoints are governed by token-based and query-based rate limits. Token-based rate limits control the maximum number of tokens that can be processed per minute and are enforced separately for input and output tokens.

- **Input tokens per minute (ITPM)**: The maximum number of input tokens (from your prompts) that can be processed within a 60-second window. An ITPM rate limit controls the input token throughput of an endpoint.
- **Output tokens per minute (OTPM)**: The maximum number of output tokens (from the model's responses) that can be generated within a 60-second window. An OTPM rate limit controls the output token throughput of an endpoint.
- **Queries per hour**: The maximum number of queries or requests that can be processed within a 60 minute window. For production applications with sustained usage patterns, Databricks recommends provisioned throughput endpoints, which provide guaranteed capacity.

### How limits are tracked and enforced

The most restrictive rate limit (ITPM, OTPM, QPH) applies at any given time. For example, even if you haven't reached your ITPM limit, you might still be rate-limited if you exceed the QPH or OTPM limit. When either ITPM or OTPM limit is reached, subsequent requests receive a 429 error that indicates too many requests were received. This message persists until the rate limit window resets.

Databricks tracks and enforces tokens per minute (TPM) rate limits using the following features:

| Feature | Details |
| --- | --- |
| Token accounting and pre-admission checks | - **Input token counting**: Input tokens are counted from your actual prompt at request time. - **Output token estimation**: If you provide `max_tokens` in your request, Databricks uses this value to estimate and reserve output token capacity **before** the request is admitted for processing. - **Pre-admission validation**: Databricks checks if your request would exceed ITPM or OTPM limits before processing begins. If `max_tokens` would cause you to exceed OTPM limits, Databricks rejects the request immediately with a 429 error. - **Actual vs estimated output**: After the response is generated, the actual output tokens are counted. **Importantly, if the actual token usage is less than the reserved `max_tokens`, Databricks credits the difference back to your rate limit allowance**, making those tokens immediately available for other requests. - **No max\_tokens specified**: If you don't specify `max_tokens`, Databricks uses a default reservation, and the actual token count is reconciled after generation. |
| Burst capacity and smoothing | - **Burst buffer**: The rate limiter includes a small buffer to accommodate short bursts of traffic above the nominal rate. - **Sliding window**: Token consumption is tracked using a sliding window algorithm that provides smoother rate limiting than hard per-minute boundaries. - **Token bucket algorithm**: Databricks uses a token bucket implementation that allows for some burst capacity while maintaining the average rate limit over time. |

The following is an example of how pre-admission checking and the credit-back behavior work.

```python
# Request with max_tokens specified
request = {
    "prompt": "Write a story about...",  # 10 input tokens
    "max_tokens": 500  # System reserves 500 output tokens
}

# Pre-admission check:
# - Verifies 10 tokens against ITPM limit
# - Reserves 500 tokens against OTPM limit
# - If either would exceed limits, returns 429 immediately

# If admitted, actual response uses only 350 tokens
# The system credits back 150 tokens (500 - 350) to your OTPM allowance
# These 150 tokens are immediately available for other requests
```

### Maximum output tokens for open models

Each open model has a maximum number of output tokens it can generate in a single response. The following table lists the maximum for each model available on your cloud.

| Model | Maximum output tokens |
| --- | --- |
| DeepSeek V4.1 Flash | 384,000 |
| Alibaba Cloud Qwen3.5 122B A10B (Public Preview) | 25,000 |
| OpenAI GPT OSS 120B | 25,000 |
| OpenAI GPT OSS 20B | 25,000 |
| Alibaba Cloud Qwen3-Next 80B A3B Instruct (Beta) | 10,000 |
| Google Gemma 3 12B | 8,192 |
| Meta Llama 4 Maverick | 8,192 |
| Meta Llama 3.3 70B Instruct | 8,192 |
| Meta Llama 3.1 70B Instruct | 8,192 |
| Meta Llama 3.1 8B Instruct | 8,192 |
| Meta Llama 3.1 405B Instruct | 4,096 |

### Rate limits by model

The following tables summarize the ITPM, OTPM, and QPH rate limits for pay-per-token Foundation Model API endpoints for workspaces on the *Enterprise workspace platform tier*:

Note

For models that support provisioned throughput, create a [provisioned throughput endpoint](<../deploy_prov_throughput_foundation_model_apis.md>) if the pay-per-token limits don't meet your use case requirements.

### Partner model token quota levels

The partner-model token quota ladder has three numbered tiers. Partner models default to Tier 1 unless a model-specific provider-capacity constraint requires a lower limit. These quota tiers are separate from your [workspace platform tier](https://www.databricks.com/product/pricing/platform-addons).

| Quota level | ITPM limit | OTPM limit | Availability |
| --- | --- | --- | --- |
| Tier 1 | 1,000,000 | 100,000 | Applied automatically to partner models unless a model-specific provider-capacity exception applies |
| Tier 2 | 5,000,000 | 500,000 | Available through the quota request flow |
| Tier 3 | 10,000,000 | 1,000,000 | Available through the quota request flow |

Custom token limits require a capacity review by Databricks and are outside these three tiers. Token quota tiers change only ITPM and OTPM limits; RPS, QPS, RPH, and QPH limits remain model-specific. A partner model retains a lower default only for a model-specific provider-capacity constraint. Open models retain the defaults shown in the following tables.

| **Large language models** | ITPM limit | OTPM limit | QPH limit |
| --- | --- | --- | --- |
| Gemini 4 Argon | 1,000,000 | 100,000 | 360,000 |
| Gemini 3.1 Flash Lite | 1,000,000 | 100,000 | 360,000 |
| Qwen3.5 122B A10B (Public Preview) | 1,000,000 | 100,000 | 360,000 |
| Qwen3-Next 80B A3B Instruct (Beta) | 1,000,000 | 100,000 | 360,000 |
| GPT OSS 120B | 1,000,000 | 100,000 | 360,000 |
| GPT OSS 20B | 1,000,000 | 100,000 | 360,000 |
| Gemma 3 12B | 1,000,000 | 100,000 | 360,000 |
| Llama 4 Maverick | 1,000,000 | 100,000 | 360,000 |
| Llama 3.3 70B Instruct | 1,000,000 | 100,000 | 360,000 |
| Llama 3.1 8B Instruct | 1,000,000 | 100,000 | 360,000 |
| OpenJev (Qwen3.5 4B) | 2,000,000 | 40,000 | 7,200 |
| DeepSeek V4.1 Flash | 2,000,000 | 40,000 | 7,200 |

| **Anthropic Claude models** | ITPM limit | OTPM limit | QPH limit |
| --- | --- | --- | --- |
| Claude Fable 5.1 | 1,000,000 | 100,000 | 360,000 |
| Claude Fable 5 | 1,000,000 | 100,000 | 360,000 |
| Claude Haiku 5.5 | 200,000 | 20,000 | 360,000 |
| Claude Haiku 4.5 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 5 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 5.5 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 4.8 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 4.7 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 4.6 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 4.5 | 1,000,000 | 100,000 | 360,000 |
| Claude Opus 4.1 | 1,000,000 | 100,000 | 360,000 |
| Claude Sonnet 5 | 1,000,000 | 100,000 | 360,000 |
| Claude Sonnet 5.5 | 1,000,000 | 100,000 | 360,000 |
| Claude Sonnet 4.6 | 1,000,000 | 100,000 | 360,000 |
| Claude Sonnet 4.5 | 1,000,000 | 100,000 | 360,000 |

| **Embedding models** | ITPM limit | OTPM limit | QPH limit |
| --- | --- | --- | --- |
| Qwen3-Embedding-0.6B | N/A | N/A | 2,160,000 |
| GTE Large (En) | N/A | N/A | 540,000 |
| BGE Large (En) | N/A | N/A | 2,160,000 |
