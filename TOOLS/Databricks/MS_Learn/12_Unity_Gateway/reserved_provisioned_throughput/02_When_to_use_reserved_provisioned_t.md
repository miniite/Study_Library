---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/02_When_to_use_reserved_provisioned_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - When to use reserved provisioned throughput

[← What is reserved provisioned throughput?](<01_What_is_reserved_provisioned_throu.md>) · [Supported models →](<03_Supported_models.md>) · section 2/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reserved provisioned throughput is designed for workloads that need dependable capacity rather than best-effort access to a shared pool. Databricks recommends it when:

- You are powering a business-critical application or agent, where a production feature depends on the model and cannot compete with other traffic for shared capacity.
- You need more consistent availability and uptime than shared pay-per-token, so heavy demand on the shared pool has less impact on your throughput.
- You are scaling to high or sustained volumes of predictable traffic, and are hitting capacity or rate-limit constraints on pay-per-token or priority pay-per-token.

If your traffic is exploratory or low-volume, see [pay-per-token](<../foundation_model_apis.md#token-foundation-apis>) or [priority pay-per-token](<../priority_mode.md>).
