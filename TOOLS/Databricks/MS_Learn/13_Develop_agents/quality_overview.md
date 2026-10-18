---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve RAG application quality

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Get an overview of the key elements of retrieval augmented generation quality: the data pipeline and the RAG chain.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-overview](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an overview of how you can refine each component to increase the quality of your retrieval augmented generation (RAG) application.

There are myriad “knobs” to tune at every point in both the offline data pipeline, and online RAG chain. While there are countless others, the article focuses on the most important knobs that have the greatest impact on the quality of your RAG application. Databricks recommends starting with these knobs.

## Two types of quality considerations

From a conceptual point of view, it's helpful to view RAG quality knobs through the lens of the two key types of quality issues:

- **Retrieval quality:** Are you retrieving the most relevant information for a given retrieval query?

  It's difficult to generate high-quality RAG output if the context provided to the LLM is missing important information or contains superfluous information.
- **Generation quality:** Given the retrieved information and the original user query, is the LLM generating the most accurate, coherent, and helpful response possible?

  Issues here can manifest as hallucinations, inconsistent output, or failure to directly address the user query.

RAG apps have two components that can be iterated on to address quality challenges: data pipeline and the chain. It's tempting to assume a clean division between retrieval issues (simply update the data pipeline) and generation issues (update the RAG chain). However, the reality is more nuanced. Retrieval quality can be influenced by both the data pipeline (for example, parsing/chunking strategy, metadata strategy, embedding model) and the RAG chain (for example, user query transformation, number of chunks retrieved, re-ranking). Similarly, generation quality will invariably be impacted by poor retrieval (for example, irrelevant or missing information affecting model output).

This overlap underscores the need for a holistic approach to RAG quality improvement. By understanding which components to change across both the data pipeline and RAG chain, and how these changes affect the overall solution, you can make targeted updates to improve RAG output quality.

## [Data pipeline quality considerations](<quality_data_pipeline_rag/_index.md>)

![Diagram of the components of the data pipeline that affect quality.](<../_media/data_pipeline_quality_e7defc_656ee4.png>)

Key considerations about the data pipeline:

- The composition of the input data corpus.
- How raw data is extracted and transformed into a usable format (for example, parsing a PDF document).
- How documents are split into smaller chunks and how those chunks are formatted (for example, chunking strategy, and chunk size).
- The metadata (like section title or document title) extracted about each document and/or chunk. How this metadata is included (or not included) in each chunk.
- The embedding model used to convert text into vector representations for similarity search.

## [RAG chain](<quality_rag_chain/_index.md>)

![Diagram of the components of the RAG chain that affect quality.](<../_media/rag_chain_quality_ac2194_a1dba7.png>)

- The choice of LLM and its parameters (for example, temperature and max tokens).
- The retrieval parameters (for example, the number of chunks or documents retrieved).
- The retrieval approach (for example, keyword vs. hybrid vs. semantic search, rewriting the user's query, transforming a user's query into filters, or re-ranking).
- How to format the prompt with the retrieved context to guide the LLM toward quality output.
