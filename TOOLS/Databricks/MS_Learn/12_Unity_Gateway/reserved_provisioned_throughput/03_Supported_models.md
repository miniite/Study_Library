---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/03_Supported_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - Supported models

[← When to use reserved provisioned throughput](<02_When_to_use_reserved_provisioned_t.md>) · [How reserved provisioned throughput works →](<04_How_reserved_provisioned_throughpu.md>) · section 3/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reserved provisioned throughput is available on supported foundation models. Azure Databricks curates eligibility per model, and the create flow shows only the models that you can reserve.

Reserved provisioned throughput is available for the following models:

| Provider | Model | Endpoint name |
| --- | --- | --- |
| Zhipu AI | [GLM 5.3](<../supported_models/_index.md>) | `databricks-glm-5-3` |
| Zhipu AI | [GLM 5.3 Flash](<../supported_models/_index.md>) | `databricks-glm-5-3-flash` |
| Zhipu AI | [GLM 5.2 (legacy)](<../supported_models/_index.md>) | `databricks-glm-5-2` |
| Moonshot AI | [Kimi K3](<../supported_models/_index.md>) | `databricks-kimi-k3` |
| DeepSeek | [DeepSeek V4.1 Flash](<../supported_models/_index.md>) | `databricks-deepseek-v4-1-flash` |
| Alibaba Cloud | [Qwen3.5 122B A10B](<../supported_models/_index.md>) | `databricks-qwen35-122b-a10b` |

Note

Qwen3.5 122B A10B is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Reach out to your Databricks account team for enablement.
