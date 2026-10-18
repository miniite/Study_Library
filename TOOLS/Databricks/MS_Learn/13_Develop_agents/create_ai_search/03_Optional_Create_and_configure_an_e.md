---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search/03_Optional_Create_and_configure_an_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes - (Optional) Create and configure an endpoint to serve the embedding model

[← Create an AI Search endpoint](<02_Create_an_AI_Search_endpoint.md>) · [Create an AI Search index →](<04_Create_an_AI_Search_index.md>) · section 3/5 of [Create AI Search endpoints and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you choose to have Databricks compute the embeddings, you can use a pre-configured Foundation Model APIs endpoint or create a model serving endpoint to serve the embedding model of your choice. See [Pay-per-token Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md#token-foundation-apis>) or [Create foundation model serving endpoints](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>) for instructions. For example notebooks, see [AI Search example notebooks](<../example_notebooks.md>).

When you configure an embedding endpoint, Databricks recommends that you remove the default selection of **Scale to zero**. Serving endpoints can take a couple of minutes to warm up, and the initial query on an index with a scaled down endpoint might timeout.

Note

The AI Search index initialization might time out if the embedding endpoint isn't configured appropriately for the dataset. You should only use CPU endpoints for small datasets and tests. For larger datasets, use a GPU endpoint for optimal performance.
