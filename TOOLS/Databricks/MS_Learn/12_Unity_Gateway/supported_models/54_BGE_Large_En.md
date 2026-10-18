---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/54_BGE_Large_En"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - BGE Large (En)

[← GTE Large (En)](<53_GTE_Large_En.md>) · [overview ↑](<_index.md>) · section 54/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 54/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model service name**: `system.ai.bge-large-en`

**Endpoint name**: `databricks-bge-large-en`

**Supported inputs**: text

[BAAI General Embedding (BGE)](https://huggingface.co/BAAI/bge-large-en-v1.5) is a text embedding model that can map any text to a 1024-dimension embedding vector and an embedding window of 512 tokens. These vectors can be used in vector indexes for LLMs, and for tasks like retrieval, classification, question-answering, clustering, or semantic search. This endpoint serves the English version of the model and generates normalized embeddings.

Embedding models are especially effective when used in tandem with LLMs for retrieval augmented generation (RAG) use cases. BGE can be used to find relevant text snippets in large chunks of documents that can be used in the context of an LLM.

In RAG applications, you may be able to improve the performance of your retrieval system by including an instruction parameter. The BGE authors recommend trying the instruction `"Represent this sentence for searching relevant passages:"` for query embeddings, though its performance impact is domain dependent.

## Additional resources

- [Use foundation models](<../score_foundation_models/_index.md>)
- [Foundation model REST API reference](<../api_reference/_index.md>)
- [Applicable model terms](<../acceptable_use_models.md>)
