---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/limits/04_Provisioned_throughput_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs limits and quotas - Provisioned throughput limits

[← Monitoring and troubleshooting](<03_Monitoring_and_troubleshooting.md>) · [Resource and payload limits for Foundation models and external models →](<05_Resource_and_payload_limits_for_Fo.md>) · section 4/5 of [Foundation Model APIs limits and quotas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about limits and quotas for Databricks Foundation Model APIs workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For production workloads that require higher limits, provisioned throughput endpoints offer:

- **No TPM restrictions**: Processing capacity based on provisioned resources
- **Higher rate limits**: Up to 200 queries per second per workspace
- **Predictable performance**: Dedicated resources ensure consistent latency

### Output token limits

The following table summarizes the output token limits for each supported model:

| Model | Output token limit |
| --- | --- |
| GPT OSS 120B | 25,000 |
| GPT OSS 20B | 25,000 |
| Gemma 3 12B | 8,192 |
| Llama 4 Maverick | 8,192 |
| Llama 3.1 70B | 8,192 |
| Llama 3.1 8B | 8,192 |

### Additional limits

The following are limitations for provisioned throughput workloads:

- To deploy a Meta Llama model from `system.ai` in Unity Catalog, you must choose the applicable **Instruct** version. Base versions of the Meta Llama models are not supported for deployment from Unity Catalog. See [Deploy provisioned throughput endpoints](<../deploy_prov_throughput_foundation_model_apis.md#uc>).
- For provisioned throughput workloads that use **Llama 4 Maverick**:
  - Support for this model on provisioned throughput workloads is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).
  - Autoscaling is not supported.
  - Metrics panels are not supported.
  - Traffic splitting is not supported on an endpoint that serves Llama 4 Maverick. You cannot serve multiple models on an endpoint that serves Llama 4 Maverick.

## Regional availability and data processing

For Databricks-hosted foundation model region availability, see [Foundation Model overview](<../model_region_availability.md>).

For data processing and residency details, see  [Data processing and residency](<../compliance.md#data-process>).
