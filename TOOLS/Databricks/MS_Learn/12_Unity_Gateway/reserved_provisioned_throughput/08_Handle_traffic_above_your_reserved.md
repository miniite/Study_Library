---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/08_Handle_traffic_above_your_reserved"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - Handle traffic above your reserved capacity

[← Create a reserved provisioned throughput endpoint](<07_Create_a_reserved_provisioned_thro.md>) · [overview ↑](<_index.md>) · section 8/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A reserved provisioned throughput endpoint serves traffic from your reserved capacity only. Azure Databricks does not route overflow to pay-per-token automatically. When traffic exceeds your reserved capacity, whether from a burst or because a reservation has expired, those requests are rejected with a rate-limit error.

To keep serving that overflow, configure a fallback on the [Unity Gateway model service](<../model_services/_index.md>) in front of your endpoint. Set your reserved provisioned throughput endpoint as the primary destination and a pay-per-token or [priority pay-per-token](<../priority_mode.md>) endpoint as the fallback. When the reserved endpoint returns a rate-limit error, the model service retries the request against the fallback destination, so your workload keeps running and you pay per-token only for the overflow.

For setup steps, see [Configure routing and fallbacks for models](<../configure_traffic_splitting.md#fallbacks>).

## Limitations

- You can create one reserved provisioned throughput endpoint per model, per workspace, in the current release.
- Reservations are prepaid and run for their full term. You can't cancel a reservation partway through.
- You can't delete an endpoint that has an active reservation until the reservation ends.
- Users without `MANAGE` on the model see read-only views.

For more Foundation Model APIs limits, see [Foundation Model APIs limits and quotas](<../limits/_index.md>).

## Additional resources

- [Priority pay-per-token for Foundation Model APIs](<../priority_mode.md>)
- [Foundation model REST API reference](<../api_reference/_index.md>)
- [foundation model Unity Catalog permissions](<../model_uc_permissions.md>)
- [Databricks Foundation Model APIs](<../foundation_model_apis.md>)
