---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/07_Create_a_reserved_provisioned_thro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - Create a reserved provisioned throughput endpoint

[← How pricing works](<06_How_pricing_works.md>) · [Handle traffic above your reserved capacity →](<08_Handle_traffic_above_your_reserved.md>) · section 7/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create reserved provisioned throughput from Unity Gateway.

1. In Unity Gateway, select **+ Model**.
2. Name the model service.
3. For the **Destination**, choose provisioned throughput, then select the link to create a new serving endpoint in the workspace. The **Set up a provisioned throughput endpoint** dialog opens.

   ![Set up a provisioned throughput endpoint dialog with a foundation model, model units, and reservation term selected.](<../../_media/reserved_pt_setup_ae5be8_cec3c8.png>)
4. Select an eligible foundation model.
5. Set your **model units**, in increments of 50. To size the pool, select **Estimate model units**, enter your expected workload (requests per minute, average input and output tokens per request, and your expected cache hit rate), and the estimator returns the model units you need. See [Decide how much to reserve](#decide-how-much-to-reserve).

   
6. Pick a **reservation term**: 1 month or 3 months. A longer term carries a lower per-unit rate.
7. Review your model units and term, then create the endpoint. Azure Databricks provisions the dedicated capacity.

Note

An endpoint's capacity type is fixed when you create it. You can't convert an existing endpoint to reserved provisioned throughput later. Create a new reserved provisioned throughput endpoint instead.

## View and monitor

The endpoint detail page shows an **Active configuration** section headed **Reserved provisioned throughput** that lists your reserved model units and each reservation's term, expiry date, and status. When an endpoint holds multiple stacked reservations, from scale-ups or upgrades, they appear as a list.

![Reserved provisioned throughput endpoint overview showing status and the active reservation's term, model units, and expiry.](<../../_media/reserved_pt_endpoint_overview_1382b1_c47964.png>)

The **Metrics** tab shows the usual serving telemetry, including requests per minute, error count, latency (p50, p90, p95, and p99), token counts, and time-to-first-token, so you can watch usage and decide when to scale.

## Scale up capacity

To add capacity, open **Edit** > **Add capacity**, enter the number of model units to add (in increments of 50), and choose a term. This creates a new reservation stacked on top of your existing ones. It does not modify or interrupt what you already have. The detail page then lists each reservation, expiring on its own schedule.

![Add capacity tab on the Edit serving endpoint page, adding model units on a new reservation term.](<../../_media/reserved_pt_add_capacity_0fbeb2_5debf8.png>)

## Expiry

- At expiry, the reserved pool lapses. Traffic is then handled like any traffic above your reserved capacity: it goes to your configured pay-per-token fallback, or is rate-limited if you have no fallback. See [Handle traffic above your reserved capacity](#spillover).
- To keep reserved capacity after a term ends, create a new reservation before the current one expires. See [Scale up capacity](#scale-up).
- Expired reservations stay visible with an **Expired** badge and are retained, not deleted.
