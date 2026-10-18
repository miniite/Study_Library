---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_rag_chain/01_Query_understanding"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve RAG chain quality - Query understanding

[← overview](<_index.md>) · [Retrieval →](<02_Retrieval.md>) · section 1/5 of [Improve RAG chain quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - The article describes the data pipeline and the steps for processing data for retrieval augmented generation (RAG).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using the user query directly as a retrieval query can work for some queries. However, it is generally beneficial to reformulate the query before the retrieval step. Query understanding comprises a step (or series of steps) at the beginning of a chain to analyze and transform user queries to better represent intent, extract relevant information, and ultimately help the subsequent retrieval process. Approaches to transforming a user query to improve retrieval include:

1. **Query rewriting:** Query rewriting involves translating a user query into one or more queries that better represent the original intent. The goal is to reformulate the query in a way that increases the likelihood of the retrieval step finding the most relevant documents. This can be particularly useful when dealing with complex or ambiguous queries that might not directly match the terminology used in the retrieval documents.

   Examples:

   - Paraphrasing conversation history in a multi-turn chat
   - Correcting spelling mistakes in the user's query
   - Replacing words or phrases in the user query with synonyms to capture a broader range of relevant documents

   Important

   Query rewriting must be done in conjunction with changes to the retrieval component
2. **Filter extraction:** In some cases, user queries may contain specific filters or criteria that can be used to narrow down the search results. Filter extraction involves identifying and extracting these filters from the query and passing them to the retrieval step as additional parameters. This can help improve the relevance of the retrieved documents by focusing on specific subsets of the available data.

   Examples:

   - Extracting specific time periods mentioned in the query, such as “articles from the last 6 months” or “reports from 2023”.
   - Identifying mentions of specific products, services, or categories in the query, such as “Databricks Professional Services” or “laptops”.
   - Extracting geographic entities from the query, such as city names or country codes.

   Note

   Filter extraction must be done in conjunction with changes to both metadata extraction [data pipeline](<../quality_data_pipeline_rag/_index.md>) and [retriever chain](#retrieval) components. The metadata extraction step should ensure that the relevant metadata fields are available for each document/chunk, and the retrieval step should be implemented to accept and apply extracted filters.

In addition to query rewriting and filter extraction, another important consideration in query understanding is whether to use a single LLM call or multiple calls. While using a single call with a carefully crafted prompt can be efficient, there are cases where breaking down the query understanding process into multiple LLM calls can lead to better results. This, by the way, is a generally applicable rule of thumb when you are trying to implement a number of complex logic steps into a single prompt.

For example, you might use one LLM call to classify the query intent, another to extract relevant entities, and a third to rewrite the query based on the extracted information. Although this approach may add some latency to the overall process, it can allow for more fine-grained control and potentially improve the quality of the retrieved documents.

### Multistep query understanding for a support bot

Here's how a multi-step query understanding component might look for a customer support bot:

1. **Intent classification:** Use an LLM to classify the user's query into predefined categories, such as “product information”, “troubleshooting”, or “account management”.
2. **Entity extraction:** Based on the identified intent, use another LLM call to extract relevant entities from the query, such as product names, reported errors, or account numbers.
3. **Query rewriting:** Use the extracted intent and entities to rewrite the original query into a more specific and targeted format, for example, “My RAG chain is failing to deploy on Model Serving, I'm seeing the following error…”.
