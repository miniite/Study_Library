---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/06_Step_5_Run_the_load_test"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 5. Run the load test

[← Step 3. Design your query set](<05_Step_3_Design_your_query_set.md>) · [Step 6. Interpret results →](<07_Step_6_Interpret_results.md>) · section 6/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Connectivity check and warmup

Before the load test begins, the notebook performs two setup steps:

1. **Connectivity check**: Sends a single probe query using the service principal credentials. If the endpoint returns a 401 or 403 error, the notebook fails immediately with a clear `PermissionError` instead of running a full load test that produces only error data. This saves time when credentials or permissions are misconfigured.
2. **Warmup test** (1 minute): Runs a short low-concurrency test that warms up endpoint caches and validates end-to-end request flow. The warmup results are not used for performance metrics. In binary search mode, the warmup latency is also used as the baseline for Little's Law concurrency estimation.

### Main load test series

The notebook runs a series of tests with increasing client concurrency:

- Start: Low concurrency (for example, 5 concurrent clients)
- Middle: Medium concurrency (for example, 10, 20, or 50 clients)
- End: High concurrency (for example, over 100 clients)

Each test runs for the duration configured in `step_duration_seconds` (5-10 minutes recommended).

### What the notebook measures

The notebook measures and reports the following:

**Latency metrics:**

- **P50 (median):** Half of queries are faster than this.
- **P95:** 95% of queries are faster than this. This is a key SLA metric.
- **P99:** 99% of queries are faster than this.
- **Max:** Worst-case latency.

**Throughput metrics:**

- **RPS (requests per second):** Successful queries per second.
- **Total queries:** Number of completed queries.
- **Success rate:** Percentage of successful queries.

**Errors:**

- Query failures by type
- Exception messages
- Timeout counts

### Results storage

If the `output_table` parameter is set, the notebook stores one row per concurrency level (or per binary search step) into a Unity Catalog Delta table. The table is created automatically on the first run and appended to on subsequent runs. Each row includes `run_name`, `exploration_mode`, concurrency, success/failure rates, latency percentiles, RPS, and binary-search-specific fields (`bs_step`, `bs_target_qps`, `bs_outcome`). This lets you compare runs over time using SQL or BI tools.

### Running as a Databricks Job

All notebook parameters are defined as `dbutils.widgets`, which map directly to Databricks Job parameters. To schedule or automate load tests:

1. Create a Job with the notebook as the task.
2. Set the widget values as Job parameters. No code edits are needed.
3. Attach the Job to a single-node cluster with many CPU cores (Locust benefits from parallel workers).
4. Run on demand or on a schedule for recurring baseline tests.
