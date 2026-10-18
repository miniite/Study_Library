---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/cost_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cost optimization for Databricks

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/)

<!-- explainer:start -->
> **From Microsoft Learn** - Cost optimization principles for Azure Databricks: match resources to workloads, monitor and control spend, and maximize return on your data and AI investment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **cost optimization** pillar helps you deliver maximum value for a given budget on Azure Databricks. Cost efficiency is driven by business objectives and return on investment, and its principles help you both meet business goals and justify spend.

![Cost optimization architecture diagram for Databricks.](<../_media/cost_optimization_a193bd_bba4b0.png>)

## Principles of cost optimization

1. **Choose optimal resources**

   Choose the right resources that align with business goals and can handle workload performance. When onboarding new workloads, explore the different deployment options and choose the one with the best price/performance ratio.
2. **Dynamically allocate resources**

   Dynamically allocate and release resources to match performance requirements. Identify unused or underutilized resources and reconfigure, consolidate, or turn them off.
3. **Monitor and control cost**

   The cost of your workloads depends on the amount of resources consumed and the rates charged for those resources. To understand the cost of these workloads, monitor them for each resource involved. This provides a baseline for controlling consumption and costs.

   In addition, Databricks makes it easy to identify workload usage and costs accurately. This enables the transparent allocation of costs to individual workload owners. They can then measure return on investment and optimize their resources to reduce costs if necessary.
4. **Design cost-effective workloads**

   A key advantage of Databricks is its ability to scale dynamically. As a starting point, usage and performance metrics are analyzed to determine the initial number of instances. With auto-scaling, additional costs can be saved by choosing smaller instances for a highly variable workload, or by scaling out rather than up to achieve the required level of performance.

## Next: Best practices for cost optimization

See [Best practices for cost optimization](<best_practices_79a101/_index.md>).
