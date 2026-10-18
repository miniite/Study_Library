---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_units"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/model-units"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model units in provisioned throughput

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/model-units)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about model units and how they are used to measure Foundation Model APIs provisioned throughput workload capacity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/model-units](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/model-units); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model units are a unit of throughput which determine how much work your endpoint can handle per minute. When you create a new [provisioned throughput endpoint](<deploy_prov_throughput_foundation_model_apis.md>), you specify how many model units to provision for each model served.

The amount of work required to process each request to your endpoint depends on the size of both the input and the generated output. As the number of input and output tokens increases, the amount of work required to process a request also increases. Generating output tokens is more resource-intensive than processing input tokens. The work required for each request grows in a non-linear fashion as the input or output token counts increase, meaning that for a given amount of model units, your endpoint can handle either:

- **Multiple small requests** at a time.
- **Fewer long-context requests** at a time before it runs out of capacity.

For example, with a medium-sized workload with 3500 input tokens and 300 output tokens, you can estimate the tokens per second throughput for a given number of model units:

| Model | Model Units | Estimated Tokens per Second |
| --- | --- | --- |
| Llama 4 Maverick | 50 | 3250 |

## Models that use model units

All [foundation models supported for provisioned throughput](<model_region_availability.md>) provision inference capacity using *model units*, with the exception of the legacy models listed below.

Note

Model serving endpoints that serve models from the following legacy model families provision inference capacity based on tokens per second ranges configured during [endpoint creation](<deploy_prov_throughput_foundation_model_apis.md>):

- Meta Llama 3.3
- Meta Llama 3.2 3B
- Meta Llama 3.2 1B
- Meta Llama 3.1
- GTE v1.5 (English)
- BGE v1.5 (English)
- DeepSeek R1 (not available in Unity Catalog)
- Meta Llama 3
- Meta Llama 2
- DBRX
- Mistral
- Mixtral
- MPT
