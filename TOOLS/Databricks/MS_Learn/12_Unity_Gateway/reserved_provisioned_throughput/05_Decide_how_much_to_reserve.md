---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/reserved_provisioned_throughput/05_Decide_how_much_to_reserve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reserve provisioned throughput on Foundation Model APIs - Decide how much to reserve

[← How reserved provisioned throughput works](<04_How_reserved_provisioned_throughpu.md>) · [How pricing works →](<06_How_pricing_works.md>) · section 5/8 of [Reserve provisioned throughput on Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Reserve dedicated Foundation Model APIs capacity for a fixed term with reserved provisioned throughput on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

How many model units you reserve is up to you. You can put your whole workload on dedicated capacity, or reserve less and send the overflow to pay-per-token with a fallback (see [Handle traffic above your reserved capacity](#spillover)):

- **Reserve a baseline, and send peaks to a fallback.** Reserve enough model units to cover your steady, everyday traffic, and configure a fallback so bursts above that baseline run on pay-per-token. You commit to less capacity and pay per-token only for the overflow, in exchange for best-effort shared capacity on those bursts.
- **Reserve for your peak.** Reserve enough model units to cover your busiest expected load, so your whole workload runs on dedicated capacity. This gives the most consistent behavior, in exchange for a larger commitment.

Either way, you translate your workload into model units with the built-in **Estimate model units** tool in the create flow. Enter your expected request shape and the estimator returns the model units you need:

- The number of requests per minute you expect.
- The average number of input tokens per request.
- The average number of output tokens per request.
- Your expected cache hit rate.

To size a baseline, enter your typical traffic. To reserve for your peak, enter your busiest expected traffic. You can run the estimator as many times as you want before you commit.

## Reserved provisioned throughput compared to pay-per-token

Reserved provisioned throughput and pay-per-token are complementary, not either-or. You can reserve dedicated capacity for your core traffic and configure a fallback to pay-per-token for anything beyond your reserved pool. The following table shows where each option fits.

| Capability | Pay-per-token | Reserved provisioned throughput |
| --- | --- | --- |
| Pricing basis | Per token, as used | Reserved capacity, billed for the full term |
| Capacity | Shared pool, best-effort | Dedicated pool, reserved for you |
| Latency under load | Can vary with shared demand | Consistent for reserved capacity |
| Reservation | None | 1 or 3 months |
| Best for | Spiky, internal, or exploratory traffic | External, business-critical applications or agents in production |
