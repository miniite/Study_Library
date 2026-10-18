---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/performance_efficiency"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance efficiency for Databricks

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/)

<!-- explainer:start -->
> **From Microsoft Learn** - Performance efficiency principles for Azure Databricks: scale resources to match demand, use serverless compute, and design workloads for cost-effective throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **performance efficiency** pillar covers the ability of a Azure Databricks system to adapt to changes in load, scaling resources up and down to match demand.

![Performance efficiency architecture diagram for Databricks.](<../_media/performance_efficiency_cc6c5d_0105a1.png>)

## Principles of performance efficiency

1. **Use serverless architectures**

   Serverless architectures do not require customers to operate and maintain computing infrastructure in the cloud. This eliminates the operational overhead of managing cloud infrastructure and reduces transaction costs because managed services operate at cloud scale. They also provide immediate availability, out-of-the-box security, and require minimal configuration or administration.
2. **Design workloads for performance**

   For repeated workloads, such as data engineering pipelines, performance should never be an afterthought. Data must be:

   - Efficiently read from object memory.
   - Efficiently transformed.
   - Efficiently published for consumption.

   In addition, most pipelines or consumption patterns use a chain of systems. To achieve the best possible performance, the entire chain must be considered and selected for the best performance.
3. **Run performance testing in the scope of development**

   Every development workload must undergo continuous performance testing. The tests ensure that any change to the code base does not adversely affect the performance of the workload. Establish a regular schedule for running tests. Run the test as part of a scheduled event or as part of a continuous integration build pipeline.

   Establish performance baselines and determine the current efficiency of the workloads and supporting infrastructure. Measuring performance against baselines can provide strategies for improvement and determine if the application meets business objectives.

   Identify bottlenecks that may be affecting performance. These bottlenecks can be caused by code errors or misconfiguration of a service. Typically, bottlenecks get worse as load increases.
4. **Monitor performance**

   Ensure that resources and services remain accessible, and that performance meets user expectations or workload requirements. Monitoring can help you identify bottlenecks or insufficient resources, optimize configurations, and detect pipeline/workload errors.

## Next: Best practices for performance efficiency

See [Best practices for performance efficiency](<best_practices_84e801/_index.md>).
