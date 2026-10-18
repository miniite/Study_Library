---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/04_How_reserved_provisioned_throughpu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - How reserved provisioned throughput works

[← Supported models](<03_Supported_models.md>) · [Decide how much to reserve →](<05_Decide_how_much_to_reserve.md>) · section 4/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You reserve capacity in *model units*. A model unit is a unit of provisioned throughput that sets how much work your endpoint can handle per minute. More model units means more throughput held for you. You reserve model units in increments of 50, starting at a minimum of 50.

You create a *reservation* by choosing how many model units to reserve and for how long (the *term*). Azure Databricks provisions that dedicated capacity for the full term. An endpoint can hold more than one reservation at a time, and its total reserved capacity is the sum of the model units across its active reservations.

The following terms describe the pieces of a reserved provisioned throughput endpoint:

| Term | What it means |
| --- | --- |
| Model unit | The unit of provisioned capacity. More model units means more reserved throughput. Use the model unit estimator to size your pool from your expected traffic. |
| Reservation | One prepaid grant of model units and a term on an endpoint. An endpoint can hold several reservations at the same time, each with its own model units and term-end date. |
| Term | The length of a reservation: 1 month or 3 months. A longer term carries a lower per-unit rate. |
| Coverage | The total model units that your endpoint's active reservations add up to. |
| Fallback | A backup destination you configure on the model service for traffic above your coverage. Azure Databricks does not route traffic to pay-per-token automatically. Without a fallback, traffic above your coverage is rate-limited. See [Handle traffic above your reserved capacity](#spillover). |
