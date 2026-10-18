---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/06_Use_the_Python_SDK"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Use the Python SDK

[← Plan for query spikes](<05_Plan_for_query_spikes.md>) · [overview ↑](<_index.md>) · section 6/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the latest version of the Python SDK to benefit from built-in performance and reliability optimizations.

Reuse the index object across queries. Avoid calling `client.get_index(...).similarity_search(...)` in every request, as this pattern adds unnecessary latency.

Instead, initialize the index once and reuse it:

```python
# Initialize once
index = client.get_index(...)

# Then use it for every query
index.similarity_search(...)
```

This is important when using the AI Search index in MLFlow environments, where you can create the index object at endpoint initialization and then reuse it for every query.

This guidance is especially helpful in real-time, latency-sensitive applications. In RAG setups with multiple indexes or [on-behalf-of-user authorization](<../agent_authentication_model_serving/04_On_behalf_of_user_authentication.md#on-behalf-of-user-authentication>) flows, where index selection or credentials are only available at query time, initializing the index object once might not be feasible. This optimization isn't necessary in those scenarios.

## Scale endpoint throughput with high QPS

By default, standard endpoints support 20–200 QPS depending on index size. Real-time applications such as search bars, recommendation systems, and entity matching often require 100–1000+ QPS. On standard endpoints only, you can set a target QPS. Databricks provisions the infrastructure to best match that throughput level (best-effort, not guaranteed) when indexes are created or synced.

Use high QPS when:

- Your application requires more than 50 QPS of sustained throughput.
- You receive 429 (Too Many Requests) errors under normal load.
- Latency degrades as traffic ramps up, even when average utilization appears low.

You can set a target QPS using the Databricks UI, SDK, or REST API. See [Scale AI Search endpoint throughput with high QPS](<../high_qps.md>).

## Parallelize across endpoints

If [high QPS](#high-qps) is not available in your workspace, or if you need extremely high throughput beyond a single endpoint, Databricks recommends the following strategies:

- **Split indexes across endpoints.** If you have multiple indexes each of which receive a significant portion of traffic, host them on separate endpoints to reach higher total bandwidth.
- **Replicate the index across endpoints.** If most traffic hits a single index, duplicate it across multiple endpoints and split traffic evenly at the client level for linear QPS gains.

## Use load testing to ensure that your endpoints are sized correctly

A load test measures your AI Search endpoint’s performance under different levels of traffic, simulating real-world usage and helping you size your endpoint correctly to meet your production requirements. See [Configure a load test for AI Search endpoints](<../endpoint_load_test/_index.md>) for details about how to create and run a load test.
