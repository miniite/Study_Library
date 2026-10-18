---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/24_Alibaba_Cloud_Qwen3_5_122B_A10B"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Alibaba Cloud Qwen3.5 122B A10B

[← OpenJev (Qwen3.5 4B)](<23_OpenJev_Qwen3_5_4B.md>) · [Alibaba Cloud Qwen3-Embedding-0.6B →](<25_Alibaba_Cloud_Qwen3_Embedding_0_6B.md>) · section 24/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Qwen3.5 122B A10B model is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**Model service name**: `system.ai.qwen35-122b-a10b`

**Endpoint name**: `databricks-qwen35-122b-a10b`

**Supported inputs**: text

Qwen3.5 122B A10B is a hybrid Mixture-of-Experts (MoE) reasoning model built and trained by Alibaba Cloud, with 122 billion total parameters and 10 billion active parameters per inference. The model supports a 256K context window and up to 25K output tokens, and delivers strong performance on reasoning, coding, and agentic tasks. As a reasoning-only model, Qwen3.5 122B A10B always reasons before responding, and reasoning cannot be disabled.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
