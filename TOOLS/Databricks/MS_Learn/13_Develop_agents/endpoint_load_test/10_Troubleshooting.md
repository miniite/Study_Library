---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/10_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Troubleshooting

[← Step 7: Size your endpoint](<09_Step_7_Size_your_endpoint.md>) · [Summary of best practices →](<11_Summary_of_best_practices.md>) · section 10/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### All requests fail with ~10ms latency and 240-byte responses

This indicates the service principal is receiving a 401/403 response. Verify:

1. The service principal has **Can Query** permissions on the AI Search endpoint (not just the index).
2. The secret scope contains valid `service_principal_client_id` and `service_principal_client_secret` keys.
3. The OAuth secret has not expired.

The notebook includes a connectivity check that catches this before running the full load test.

### Running multiple load test jobs on the same cluster

If you run two load test jobs concurrently on the same cluster, one job might receive stale OAuth tokens or experience CPU contention with the other job's Locust workers. For reliable results, run load test jobs *one at a time* on a dedicated cluster.

### Component timing graphs are empty

The component timing graphs (`ann_time`, `embedding_gen_time`, `reranker_time`) require the endpoint to return `debug_info` in query responses. If these graphs are empty:

- Verify you are using the `fast_vs_load_test_async_load.py` script (which parses `debug_info` from responses) as the `locust_script_path`.
- Some endpoint configurations may not return `debug_info`. Self-managed embedding indexes typically return `ann_time` and `response_time` but not `embedding_gen_time` or `reranker_time`.

### Results table not queryable from a SQL warehouse

The notebook writes results from the cluster's Spark session. If a SQL warehouse shows 0 rows for a table that the notebook reports as populated, the problem might be a Unity Catalog metadata sync delay. Wait a few minutes and retry, or query the table directly from a notebook attached to the same cluster.
