---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/example_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/example-notebooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search example notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/example-notebooks)

<!-- explainer:start -->
> **From Microsoft Learn** - Example notebooks for Databricks AI Search: build and query indexes with the Python SDK, LangChain, and managed or external embedding models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/example-notebooks](https://learn.microsoft.com/en-us/azure/databricks/ai-search/example-notebooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following notebooks show how to use the AI Search Python SDK. For reference information, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

## LangChain

For more information about using LangChain with Databricks AI Search, see [Databricks vector search integration](https://python.langchain.com/docs/integrations/vectorstores/databricks_vector_search).

| Notebook | Description |
| --- | --- |
| [AI Search with the Python SDK](<vector_search_python_sdk_example.md>) | Create a search endpoint, build a delta-sync vector index, run similarity searches, and convert results to LangChain documents. |

## Use an embedding model

These notebooks show how to configure a Databricks Model Serving endpoint to generate embeddings.

| Notebook | Description |
| --- | --- |
| [Use an OpenAI embedding model](<vector_search_external_embedding_model_exampl.md>) | Use the Python SDK with an external embedding model (OpenAI) to create and query an AI Search index. |
| [Use a GTE embedding model](<vector_search_foundation_embedding_model_gte.md>) | Use the GTE foundation embedding model to load a dataset into a Delta table, chunk the text, create an AI Search endpoint and delta-sync index, and run similarity searches. |
| [Register and serve an OSS embedding model](<embedding_with_oss_models.md>) | Download an open source embedding model (`e5-small-v2`) from Hugging Face, register it to Unity Catalog, and deploy it as a Model Serving endpoint for use with Databricks AI Search. |

## Use AI Search with an OAuth token

| Notebook | Description |
| --- | --- |
| [Use AI Search with an OAuth token](<vector_search_oauth_token.md>) | Query a Databricks AI Search endpoint using the Python SDK or direct HTTP requests, authenticated using a service principal OAuth token over the network-optimized path. |
