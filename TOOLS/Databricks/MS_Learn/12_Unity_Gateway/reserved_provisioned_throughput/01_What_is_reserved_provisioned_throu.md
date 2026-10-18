---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/01_What_is_reserved_provisioned_throu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - What is reserved provisioned throughput?

[← overview](<_index.md>) · [When to use reserved provisioned throughput →](<02_When_to_use_reserved_provisioned_t.md>) · section 1/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reserved provisioned throughput is a capacity option for Azure Databricks [Foundation Model APIs](<../foundation_model_apis.md>). Instead of using a per-token offering, which draws on a shared pool of capacity, you reserve a fixed amount of dedicated capacity for a set term. You measure that capacity in *model units*, and Azure Databricks holds it for you for the length of the reservation.

Because the capacity is dedicated and reserved in advance, throughput and latency stay consistent for that capacity even when overall demand on shared pay-per-token is high. Traffic above your reserved capacity is rate-limited, not served automatically on pay-per-token. To send that overflow to pay-per-token instead of rejecting it, configure a fallback on the model service in front of your endpoint. See [Handle traffic above your reserved capacity](#spillover).
