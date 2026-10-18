---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/rag"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Example: use features with structured RAG applications

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/rag)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a structured retrieval-augmented generation (RAG) application on Databricks that looks up data from online tables using a Feature Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/rag](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Retrieval-augmented generation, or RAG, is one of the most common approaches to building AI applications. Feature engineering in Unity Catalog supports structured RAG applications using online tables. You create an online table for the structured data that the RAG application needs and host it on a feature serving endpoint. The RAG application uses the feature serving endpoint to look up relevant data from the online table.

The typical steps are as follows:

1. Create a feature serving endpoint.
2. Create a LangChainTool that uses the endpoint to look up relevant data.
3. Use the tool in the LangChain agent to retrieve relevant data.
4. Create a model serving endpoint to host the LangChain application.

The following notebook illustrates how to use Databricks online tables and feature serving endpoints for retrieval augmented generation (RAG) applications.

#### Online tables with RAG applications demo notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/structured-data-for-rag.html)
