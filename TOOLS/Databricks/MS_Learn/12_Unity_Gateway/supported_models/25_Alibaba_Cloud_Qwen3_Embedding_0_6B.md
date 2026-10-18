---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/25_Alibaba_Cloud_Qwen3_Embedding_0_6B"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Alibaba Cloud Qwen3-Embedding-0.6B

[← Alibaba Cloud Qwen3.5 122B A10B](<24_Alibaba_Cloud_Qwen3_5_122B_A10B.md>) · [Alibaba Cloud Qwen3-Next 80B A3B Instruct →](<26_Alibaba_Cloud_Qwen3_Next_80B_A3B_I.md>) · section 25/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Qwen3-Embedding-0.6B model is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**Model service name**: `system.ai.qwen3-embedding-0-6b`

**Endpoint name**: `databricks-qwen3-embedding-0-6b`

**Supported inputs**: text

[Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) is a compact text embedding model with ~600M parameters, designed for semantic tasks such as retrieval, similarity search, clustering, and classification. It encodes text into dense vectors that represent meaning rather than surface form.

The model supports 100+ languages (including code) and handles long contexts up to ~32K tokens, making it suitable for embedding long documents. It produces embeddings with a configurable dimensionality up to 1024 and is instruction-aware, allowing task-specific biasing through prompts.

Built on a transformer encoder and fine-tuned specifically for embedding generation, Qwen3-Embedding-0.6B balances embedding quality with efficient inference.

Embedding models are especially effective when used in tandem with LLMs for retrieval augmented generation (RAG) use cases. Qwen3-Embedding-0.6B can be used to find relevant text snippets in large chunks of documents that can be used in the context of an LLM.
