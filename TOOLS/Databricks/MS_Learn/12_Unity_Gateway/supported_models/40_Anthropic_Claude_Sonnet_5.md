---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/40_Anthropic_Claude_Sonnet_5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Anthropic Claude Sonnet 5

[← Anthropic Claude Sonnet 5.5](<39_Anthropic_Claude_Sonnet_5_5.md>) · [Anthropic Claude Sonnet 4.6 →](<41_Anthropic_Claude_Sonnet_4_6.md>) · section 40/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 40/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with the terms of Anthropic's [usage policy](<../acceptable_use_models.md>). See also the Databricks [Master Cloud Services Agreement](https://www.databricks.com/legal/mcsa) and where applicable, the Databricks [Business Associate Agreement](https://www.databricks.com/legal/baa).

**Model service name**: `system.ai.claude-sonnet-5`

**Endpoint name**: `databricks-claude-sonnet-5`

**Supported inputs**: text, image

Note

Claude Sonnet 5 does not support the `temperature`, `top_p`, or `top_k` sampling parameters. Requests that include these parameters return a 400 error.

Claude Sonnet 5 is Anthropic's most capable Sonnet model, designed for coding, agentic workflows, and professional work at scale. It combines near-Opus-level intelligence with Sonnet's cost efficiency and speed, making it well-suited for customer-facing agents, production coding workflows, and sophisticated content generation tasks.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

This endpoint is hosted by Databricks within the Databricks security perimeter.
