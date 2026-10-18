---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/03_Step_2_Configure_your_load_test"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 2: Configure your load test

[← Step 1: Set up service principal authentication](<02_Step_1_Set_up_service_principal_au.md>) · [Breaking point exploration (binary search mode) →](<04_Breaking_point_exploration_binary.md>) · section 3/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Notebook configuration

Configure the notebook parameters using the widgets at the top of the notebook. When running the notebook as a Databricks Job, pass these values as Job parameters. No code edits are needed.

| Parameter | Description | Recommended Value |
| --- | --- | --- |
| `endpoint_name` | Name of your AI Search endpoint | Your endpoint name |
| `index_name` | Full index name (`catalog.schema.index`) | Your index name |
| `test_table` | Source table to sample queries from (`catalog.schema.table`) | Your index input table |
| `query_column` | Text column to use for managed embeddings | Leave as `text` or set to your column name |
| `embedding_column` | Column containing precomputed embedding vectors. Only used for self-managed embeddings. | Leave blank for managed embeddings |
| `sample_size` | Number of queries to sample for the test | `1000` |
| `target_concurrencies` | Comma-separated list of concurrent client counts to test | `5,10,20,50` |
| `step_duration_seconds` | Duration in seconds per concurrency level. One value applies to all levels, or provide one per level as a comma-separated list. | `300` (5 minutes) |
| `secret_scope_name` | Name of your Databricks secret scope | Your scope name |
| `locust_script_path` | Workspace path to the `fast_vs_load_test_async_load.py` script | `/Workspace/Users/<your-username>/fast_vs_load_test_async_load.py` |
| `output_table` | (Optional) Delta table to store results in (`catalog.schema.table`). Created automatically on first run. | `catalog.schema.load_test_results` |
| `run_name` | Name or comment to tag this run for later analysis | A descriptive label |
| `exploration_mode` | `gradual` sweeps through `target_concurrencies` in order. `binary_search` finds the breaking point automatically (see [Breaking point exploration](#breaking-point)). | `gradual` |
| `max_target_qps` | (`binary_search` only) Upper bound for the QPS search | `500` |
| `exploration_steps` | (`binary_search` only) Maximum number of binary search iterations | `8` |
| `error_rate_threshold` | (`binary_search` only) Maximum acceptable error rate (%) for a step to be counted as a success | `1.0` |
| `num_results` | Number of results to return per query | `10` |
| `columns_to_return` | Comma-separated list of columns to return in query results (for example, `id,text`). Leave blank to return all columns. | Leave blank for default |

### Managed vs. self-managed embeddings

The notebook supports both managed embeddings (where Databricks generates embeddings at query time) and self-managed embeddings (where you pass precomputed vectors directly). Configure the appropriate parameters based on your index type.

| Index type | Parameter to set | Leave unset |
| --- | --- | --- |
| **Managed embeddings** (Delta Sync index with Databricks-managed embedding model) | `query_column`: the text column name to use as the query | `embedding_column` (leave blank) |
| **Self-managed embeddings** (Delta Sync or Direct Vector Access index with precomputed vectors) | `embedding_column`: the column containing precomputed embedding vectors | `query_column` |

Note

For managed embedding indexes, the load test measures end-to-end latency including embedding generation time. If your embedding endpoint scales to zero, cold-start overhead will appear in the first test run. See [Identify the embedding model bottleneck](#embedding-bottleneck) for how to isolate embedding latency from search latency.

### Why 5-10 minutes?

A minimum test duration of 5 minutes is critical.

- Initial queries may include cold-start overhead.
- Endpoints need time to reach steady-state performance.
- Auto-scaling of the model serving endpoints (if enabled) takes time to activate.
- Short tests miss throttling behaviors under sustained load.

The following table shows recommended test durations depending on your test goal.

| Test type | Test duration | Goals of test |
| --- | --- | --- |
| Quick smoke test | 2-3 minutes | Verify basic functionality |
| Performance baseline | 5-10 minutes | Reliable steady-state metrics |
| Stress testing | 15-30 minutes | Identify resource exhaustion |
| Endurance testing | 1-4 hours | Degradation, latency stability |
