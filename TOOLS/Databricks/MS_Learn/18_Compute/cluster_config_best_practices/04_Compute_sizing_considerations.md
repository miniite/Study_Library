---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices/04_Compute_sizing_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices - Compute sizing considerations

[← Performance](<03_Performance.md>) · [Compute configuration examples →](<05_Compute_configuration_examples.md>) · section 4/5 of [Classic compute configuration best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The following recommendations assume that you have unrestricted cluster creation. Workspace admins should only grant this privilege to advanced users.

People often think of compute size in terms of the number of workers, but there are other important factors to consider:

- Total executor cores (compute): The total number of cores across all executors. This determines the maximum parallelism of a compute.
- Total executor memory: The total amount of RAM across all executors. This determines how much data can be stored in memory before spilling it to disk.
- Executor local storage: The type and amount of local disk storage. Local disk is primarily used in the case of spills during shuffles and caching.

Additional considerations include worker instance type and size, which also influence the factors above. When sizing your compute, consider:

- How much data will your workload consume?
- What's the computational complexity of your workload?
- Where are you reading data from?
- How is the data partitioned in external storage?
- How much parallelism do you need?

There is a balancing act between the number of workers and the size of worker instance types. Configuring compute with two workers, each with 16 cores and 128 GB of RAM, has the same compute and memory as configuring compute with 8 workers, each with 4 cores and 32 GB of RAM.
