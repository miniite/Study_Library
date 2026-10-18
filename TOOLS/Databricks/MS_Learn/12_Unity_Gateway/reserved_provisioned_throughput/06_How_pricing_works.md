---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/06_How_pricing_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - How pricing works

[← Decide how much to reserve](<05_Decide_how_much_to_reserve.md>) · [Create a reserved provisioned throughput endpoint →](<07_Create_a_reserved_provisioned_thro.md>) · section 6/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reserved provisioned throughput bills on the capacity you reserve, not on the requests you send. You are billed for the entire reservation for its full term, regardless of whether you use the reserved capacity.

| What happens | How it's billed |
| --- | --- |
| Traffic within your reserved capacity | Billed as reserved capacity for the full term. |
| Traffic above your reserved capacity, with a fallback configured | Pay-per-token on the overflow only, billed by the fallback destination. |
| Traffic above your reserved capacity, with no fallback | Rate-limited, not billed. |
| Traffic after a reservation expires | Handled like any traffic above your reserved capacity: pay-per-token if you configured a fallback, otherwise rate-limited. |

- A longer term carries a lower per-unit rate than a shorter one.
- When an endpoint holds reservations of different terms at the same time, each is priced independently at its own rate.
- Specific rates depend on the model and term.

## Before you start

| Requirement | Detail |
| --- | --- |
| Model permission | You need `MANAGE` on the foundation model in Unity Catalog (the `system.ai.<model>` registered model). If you don't have it, ask an admin to grant it in Catalog Explorer. See [Foundation model Unity Catalog permissions](<../model_uc_permissions.md>). |
| An eligible model | You can create reserved provisioned throughput only on eligible models. See [Supported models](#supported-models). |
