---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/limits/02_Best_practices_for_managing_TPM_ra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs limits and quotas - Best practices for managing TPM rate limits

[← Pay-per-token endpoint rate limits](<01_Pay_per_token_endpoint_rate_limits.md>) · [Monitoring and troubleshooting →](<03_Monitoring_and_troubleshooting.md>) · section 2/5 of [Foundation Model APIs limits and quotas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about limits and quotas for Databricks Foundation Model APIs workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Step 1. Monitor token usage

Track both input and output token counts separately in your applications:

```python
# Example: Track token usage
response = model.generate(prompt)
input_tokens = response.usage.prompt_tokens
output_tokens = response.usage.completion_tokens
total_tokens = response.usage.total_tokens

# Check against limits
if input_tokens > ITPM_LIMIT or output_tokens > OTPM_LIMIT:
    # Implement backoff strategy
    pass
```

### Step 2. Implement retry logic

Add exponential backoff when you encounter rate limit errors:

```python
import time
import random

def retry_with_exponential_backoff(
    func,
    initial_delay: float = 1,
    exponential_base: float = 2,
    jitter: bool = True,
    max_retries: int = 10,
):
    """Retry a function with exponential backoff."""

    num_retries = 0
    delay = initial_delay

    while num_retries < max_retries:
        try:
            return func()
        except Exception as e:
            if "rate_limit" in str(e) or "429" in str(e):
                num_retries += 1

                if jitter:
                    delay *= exponential_base * (1 + random.random())
                else:
                    delay *= exponential_base

                time.sleep(delay)
            else:
                raise e

    raise Exception(f"Maximum retries {max_retries} exceeded")
```

### Step 3. Optimize token usage

- **Minimize prompt length**: Use concise, well-structured prompts
- **Control output length**: Use `max_tokens` parameter to limit response size
- **Batch efficiently**: Group related requests when possible while staying within limits

### Step 4. Consider model selection

- **Smaller models for high-volume tasks**: Use models like GPT OSS 20B for tasks that require higher throughput.
- **Large models for complex tasks**: Reserve GPT OSS 120B for tasks that require maximum capability.
