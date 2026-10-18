---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/08_Identify_the_embedding_model_bottl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Identify the embedding model bottleneck

[← Step 6. Interpret results](<07_Step_6_Interpret_results.md>) · [Step 7: Size your endpoint →](<09_Step_7_Size_your_endpoint.md>) · section 8/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your index uses managed embeddings, the load test notebook captures per-component timing through the `debug_level=1` parameter on each query. The results table includes:

- `ann_time`: time spent on approximate nearest neighbor search
- `embedding_gen_time`: time spent generating the query embedding on the model serving endpoint
- `reranker_time`: time spent on reranking (if enabled)
- `response_time`: total end-to-end response time

If `embedding_gen_time` is consistently large relative to `ann_time`, the embedding endpoint is the bottleneck, not the AI Search endpoint. Common causes:

- The embedding model serving endpoint has **Scale to zero** enabled. Disable it for production load testing. See [Avoid scale-to-zero for production](<../best_practices/04_Avoid_scale_to_zero_for_production.md#avoid-scale-to-zero-for-production>).
- The embedding endpoint does not have enough provisioned concurrency for the query rate you are testing.
- The embedding model endpoint is shared with other workloads. Use a dedicated endpoint for load testing.

Tip

To isolate AI Search performance from embedding model performance, switch to **self-managed embeddings** for load testing. Pass precomputed vectors in the `EMBEDDING_COLUMN` parameter instead of text queries. This removes embedding latency from the measurement entirely.
