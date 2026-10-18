---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_rag_chain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve RAG chain quality

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain)

<!-- explainer:start -->
> **From Microsoft Learn** - The article describes the data pipeline and the steps for processing data for retrieval augmented generation (RAG).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Diagram of the components of the RAG chain that contribute to quality.](<../../_media/rag_chain_quality_diagram_c60265_45de06.png>)

This article covers how you can improve the quality of the RAG app using components of the RAG chain.

The RAG chain takes a user query as input, retrieves relevant information given that query, and generates an appropriate response grounded on the retrieved data. While the exact steps within a RAG chain can vary widely depending on the use case and requirements, the following are the key components to consider when building your RAG chain:

1. **Query understanding:** Analyzing and transforming user queries to better represent intent and extract relevant information, such as filters or keywords, to improve the retrieval process.
2. **Retrieval:** Finding the most relevant chunks of information given a retrieval query. In the unstructured data case, this typically involves one or a combination of semantic or keyword-based search.
3. **Prompt augmentation:** Combining a user query with retrieved information and instructions to guide the LLM towards generating high-quality responses.
4. **LLM:** Selecting the most appropriate model (and model parameters) for your application to optimize/balance performance, latency, and cost.
5. **Post-processing and guardrails:** Applying additional processing steps and safety measures to ensure the LLM-generated responses are on-topic, factually consistent, and adhere to specific guidelines or constraints.

Learn more about iteratively evaluating and improving your app in [Agent development lifecycle](<../concepts/_index.md>).

## Sections (read in order)

1. [Query understanding](<01_Query_understanding.md>)
2. [Retrieval](<02_Retrieval.md>)
3. [Prompt augmentation](<03_Prompt_augmentation.md>)
4. [LLM](<04_LLM.md>)
5. [Post-processing and guardrails](<05_Post_processing_and_guardrails.md>)
