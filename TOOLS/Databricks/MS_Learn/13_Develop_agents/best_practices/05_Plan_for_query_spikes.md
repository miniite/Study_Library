---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/best_practices/05_Plan_for_query_spikes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search performance guide - Plan for query spikes

[← Avoid scale-to-zero for production](<04_Avoid_scale_to_zero_for_production.md>) · [Use the Python SDK →](<06_Use_the_Python_SDK.md>) · section 5/6 of [AI Search performance guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Tune Databricks AI Search performance: choose the right endpoint SKU, size your index, pick ANN or hybrid search, and scale endpoint throughput with high QPS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices](https://learn.microsoft.com/en-us/azure/databricks/ai-search/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes what to expect as traffic ramps up and how to stay below the critical limits that trigger latency spikes or 429 errors (Too Many Requests).

Latency stays low when the load is moderate, and gradually increases as you approach the maximum QPS capacity. When the system reaches 100% QPS capacity, it starts returning 429 errors. If you have not set up proper backoff, the app might become unresponsive.

429 errors serve as a safety mechanism to protect the system. They instruct the client to back off and retry later so the endpoint remains healthy and responsive, even under sudden traffic spikes.

As a best practice, use the [AI Search Python SDK](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html), which includes built-in backoff and retry handling.

If you use the REST API, implement exponential backoff with jitter. See [Azure antipatterns](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/retry-storm/).

## Use service principals with OAuth tokens

Use efficient authentication methods for best performance. Databricks recommends using a [service principal with OAuth token](<../ai_search/06_Data_protection_and_authentication.md#data-protection-and-authentication>) in all production environments. OAuth access tokens provide greater security, and also leverage network-optimized infrastructure to allow the system to operate at full capacity.

Avoid using personal access tokens (PATs), as they introduce network overhead, add hundreds of milliseconds of latency, and significantly reduce the QPS your endpoint can sustain.
