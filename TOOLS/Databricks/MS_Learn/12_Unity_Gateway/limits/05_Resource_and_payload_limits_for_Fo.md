---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/limits/05_Resource_and_payload_limits_for_Fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs limits and quotas - Resource and payload limits for Foundation models and external models

[← Provisioned throughput limits](<04_Provisioned_throughput_limits.md>) · [overview ↑](<_index.md>) · section 5/5 of [Foundation Model APIs limits and quotas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about limits and quotas for Databricks Foundation Model APIs workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following tables summarize resource and payload limits for endpoints serving [foundation models](<../foundation_model_apis.md#use-foundation-apis>) and [external models](<../external_models/_index.md>).

| Feature | Granularity | Limit |
| --- | --- | --- |
| Payload size | Per request | 4 MB |
| Request/response size | Per request | Any request/response over 1 MB will not be logged. |
| Queries per second (QPS) | Per workspace | 200 |
| Model execution duration | Per request | 597 seconds |
| Model execution duration for streaming requests to open models | Per request | 30 minutes |
| Overhead latency | Per request | Less than 50 milliseconds |

The 30-minute streaming limit does not apply to the legacy Meta Llama 3.1 8B, 70B, and 405B models. Streaming requests to these models use the 597-second limit.

## Additional resources

- [Foundation Model APIs overview](<../foundation_model_apis.md>)
- [Deploy provisioned throughput endpoints](<../deploy_prov_throughput_foundation_model_apis.md>)
- [Model Serving limits and regions](<../../15_Machine_learning/model_serving_limits.md>)
- [API reference](<../api_reference/_index.md>)
