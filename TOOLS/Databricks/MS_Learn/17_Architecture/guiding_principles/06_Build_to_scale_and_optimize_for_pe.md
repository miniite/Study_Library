---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/guiding_principles/06_Build_to_scale_and_optimize_for_pe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guiding principles - Build to scale and optimize for performance and cost

[← Encourage open interfaces and open formats](<05_Encourage_open_interfaces_and_open.md>) · [overview ↑](<_index.md>) · section 6/6 of [Guiding principles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Guiding principles for a Databricks well-architected platform: curate trusted data products, eliminate silos, democratize AI, and build an open lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data inevitably continues to grow and become more complex. To equip your organization for future needs, Databricks should be able to scale. For example, you should be able to add new resources easily on demand. Costs should be limited to the actual consumption.

![Build to scale and optimize for performance and cost.](<../../_media/gp_scale_optimize_performance_cost_9c673_965dde.png>)

Standard ETL processes, business reports, and dashboards often have a predictable resource need from a memory and computation perspective. However, new projects, seasonal tasks, or modern approaches like model training (churn, forecast, maintenance) generate peaks of resource need. To enable a business to perform all these workloads, a scalable platform for memory and computation is necessary. New resources must be added easily on demand, and only the actual consumption should generate costs. As soon as the peak is over, resources can be freed up again and costs reduced accordingly. Often, this is referred to as horizontal scaling (fewer or more nodes) and vertical scaling (larger or smaller nodes).

Scaling also enables businesses to improve the performance of queries by selecting nodes with more resources or clusters with more nodes. But instead of permanently providing large machines and clusters they can be provisioned on demand only for the time needed to optimize the overall performance to cost ratio. Another aspect of optimization is storage versus compute resources. Since there is no clear relation between the volume of the data and workloads using this data (for example, only using parts of the data or doing intensive calculations on small data), it is a good practice to settle on an infrastructure platform that decouples storage and compute resources.
