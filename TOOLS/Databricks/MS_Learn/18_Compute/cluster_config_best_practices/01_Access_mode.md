---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices/01_Access_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices - Access mode

[← overview](<_index.md>) · [Configuration hygiene →](<02_Configuration_hygiene.md>) · section 1/5 of [Classic compute configuration best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classic compute resources can be assigned to either standard or dedicated access mode, which determines who can attach to and use the compute resource.

Databricks recommends using standard access mode for most workloads. Standard compute can be shared by multiple users and groups while enforcing user isolation and all data access permissions. This makes it an easier-to-manage, cost-effective option for most workloads.

Only use dedicated access mode if your workload has specific standard compute limitations, such as ML Runtime on GPU, RDD APIs, or R. For more information, see [Standard compute requirements and limitations](<../standard_limitations/_index.md>).

If Unity Catalog is enabled, do not set `spark.databricks.passthrough.enabled`. Credential passthrough is a legacy access mode that is not compatible with Unity Catalog.

See [Access modes](<../configure/_index.md>).

## Databricks Runtime version

Use the latest long-term support (LTS) Databricks Runtime version. LTS versions receive extended security patches and bug fixes, ensuring your workloads stay stable and compatible with the latest platform features.

Only select a machine learning runtime if your workload uses GPUs, distributed ML training, or AutoML. Databricks Runtime for ML installs a large set of libraries that can conflict with your own dependencies if not needed, causing errors or silent correctness issues. See [Train AI and ML models](<../../15_Machine_learning/train_model.md>).
