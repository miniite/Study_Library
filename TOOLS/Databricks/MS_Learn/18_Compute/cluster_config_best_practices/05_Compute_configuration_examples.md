---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices/05_Compute_configuration_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices - Compute configuration examples

[← Compute sizing considerations](<04_Compute_sizing_considerations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Classic compute configuration best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples show compute recommendations based on specific types of workloads. These examples also include configurations to avoid and why those configurations are not suitable for the workload types.

Note

All of the examples in this section could benefit from using serverless compute rather than spinning up a new compute resource. If your workload isn't supported on serverless, use the recommendations below to help configure your classic compute resource.

### Data analysis

Data analysts typically perform processing requiring data from multiple partitions, leading to many shuffle operations. A compute resource with a smaller number of larger nodes can reduce the network and disk I/O needed to perform these shuffles.

A single-node compute with a large VM type is likely the best choice, particularly for a single analyst.

Analytical workloads will likely require reading the same data repeatedly, so recommended node types are storage optimized with disk cache enabled or instances with local storage.

Additional features recommended for analytical workloads include:

- Enable auto termination to ensure compute is terminated after a period of inactivity.
- Consider enabling autoscaling based on the analyst's typical workload.

### Basic batch ETL

For simple batch ETL jobs that don't require wide transformations, such as joins or aggregations, use instances with lower requirements for memory and storage. This might result in cost savings over other worker types.

### Complex batch ETL

For a complex ETL job, such as one that requires unions and joins across multiple tables, Azure Databricks recommends using fewer workers to reduce the amount of data shuffled. To compensate for having fewer workers, increase the size of your instances.

Complex transformations can be compute-intensive. If you observe significant spill to disk or OOM errors, increase the amount of memory available on your instances.

Optionally, use instance pools to decrease compute launch times and reduce total runtime when running job pipelines.

### Training machine learning models

To train machine learning models, Azure Databricks recommends creating a compute resource using the **Personal compute** policy.

Use a single node compute with a large node type for initial experimentation. Having fewer nodes reduces the impact of shuffles.

Adding more workers can help with stability, but avoid adding too many workers because of the overhead of shuffling data.

Recommended worker types are storage optimized with disk caching enabled, or an instance with local storage to account for repeated reads of the same data and to enable caching of training data.

Additional features recommended for machine learning workloads include:

- Enable auto termination to ensure compute is terminated after a period of inactivity.
- Use instance pools, which allow restricting compute to a pre-approved instance type.
- Ensure consistent compute configurations using policies.
