---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/06_OpenAI_GPT_5_5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - OpenAI GPT-5.5

[← OpenAI GPT-5.5 Pro](<05_OpenAI_GPT_5_5_Pro.md>) · [OpenAI GPT-5.4 mini →](<07_OpenAI_GPT_5_4_mini.md>) · section 6/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with [applicable model terms](<../acceptable_use_models.md>).

GPT-5.5 uses [extended prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching#extended-prompt-cache-retention). Cached tensors are stored in GPU-local storage for no more than 24 hours.

Note

This model is not supported in [AI Playground](<../../13_Develop_agents/ai_playground.md>). Use the [Responses API](<../api_reference/03_Responses_API.md#responses-api>) to interact with this model.

**Model service name**: `system.ai.gpt-5-5`

**Endpoint name**: `databricks-gpt-5-5`

**Supported inputs**: text, image

[GPT-5.5](https://openai.com/index/introducing-gpt-5-5/) is OpenAI's strongest frontier model for enterprise agent workflows, complex document reasoning, and long-horizon coding agents. GPT-5.5 also powers Codex, OpenAI's coding agent. This model supports multimodal inputs.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

## OpenAI GPT-5.4

Important

Customers are responsible for ensuring their compliance with [applicable model terms](<../acceptable_use_models.md>).

**Model service name**: `system.ai.gpt-5-4`

**Endpoint name**: `databricks-gpt-5-4`

**Supported inputs**: text, image

[GPT-5.4](https://openai.com/index/gpt-5-4/) is a general purpose large language model with reasoning capabilities developed by OpenAI. It delivers improved performance on complex tasks with enhanced accuracy and more deliberate scaffolded reasoning. This model supports multimodal inputs.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
