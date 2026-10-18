---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/04_Breaking_point_exploration_binary"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Breaking point exploration (binary search mode)

[← Step 2: Configure your load test](<03_Step_2_Configure_your_load_test.md>) · [Step 3. Design your query set →](<05_Step_3_Design_your_query_set.md>) · section 4/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In addition to the gradual sweep (`exploration_mode=gradual`), the notebook supports an automatic binary search mode that locates the maximum sustainable QPS without requiring you to specify the concurrency levels manually.

### How it works

Set `exploration_mode=binary_search` and specify `max_target_qps` (for example, `500`). The notebook uses [Little's Law](https://en.wikipedia.org/wiki/Little%27s_law) (`concurrency = QPS × avg_latency_sec`) to convert each QPS target to an estimated concurrency level, then runs a binary search as follows:

1. Start at `max_target_qps / 2` (250 in the example).
2. If the error rate is below `error_rate_threshold` (success), raise the lower bound and try a higher QPS (375, then 500, and so on).
3. If the error rate exceeds the threshold (failure), lower the upper bound and try halfway between the last success and failure.
4. Repeat for up to `exploration_steps` steps (default 8) or until the search range narrows to within 5% of `max_target_qps`.

The following table shows how the search converges for a hypothetical endpoint with a breaking point around 430 QPS:

| Step | Target QPS | Error rate | Outcome | New range |
| --- | --- | --- | --- | --- |
| 1 | 250 | 0.1% | SUCCESS | [250, 500] |
| 2 | 375 | 0.3% | SUCCESS | [375, 500] |
| 3 | 437 | 4.5% | FAILURE | [375, 437] |
| 4 | 406 | 0.8% | SUCCESS | [406, 437] |
| 5 | 421 | 2.1% | FAILURE | [406, 421] |

After 5–8 steps the search converges on the breaking point, roughly 406–421 QPS in this example, with far fewer test runs than an exhaustive sweep.

### When to use each mode

| Mode | When to use |
| --- | --- |
| `gradual` | You already know the expected operating range and want to characterize performance at specific concurrency levels. |
| `binary_search` | You want to find the maximum sustainable QPS quickly, without knowing the concurrency levels in advance. |
