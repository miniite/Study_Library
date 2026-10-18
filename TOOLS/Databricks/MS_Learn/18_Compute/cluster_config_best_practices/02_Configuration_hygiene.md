---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices/02_Configuration_hygiene"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices - Configuration hygiene

[← Access mode](<01_Access_mode.md>) · [Performance →](<03_Performance.md>) · section 2/5 of [Classic compute configuration best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These practices keep your compute configurations clean and your workloads portable.

### Avoid using init scripts

Init scripts can introduce unexpected behaviors, including library conflicts that break workloads and make environments less predictable. Instead, add libraries to your compute policies, use `%pip install` in notebooks, or define dependencies in an environment spec. See [Add libraries to a policy](<../../25_Administration/policies/_index.md>).

### Avoid hardcoding Spark configurations

Avoid hardcoding Spark configurations (such as `spark.executor.memory` or `spark.dynamicAllocation.*`) in compute or job definitions. Hardcoded values override the built-in optimizations that Azure Databricks provides, often leading to wasted spend or degraded performance. Use notebook-scoped session configs only when you have a specific reason to override a default.

### Avoid compute-local storage paths

Do not store data on compute-local paths, which do not persist beyond the compute's lifecycle. Instead, use Unity Catalog volumes or temporary storage. See [What are volumes?](<../../06_Data_guides/volumes_076d91.md>).

### Avoid DBFS mounts

DBFS mounts lack proper access control lists (ACLs). Instead, use Unity Catalog volumes or workspace file systems (WSFS). See [What are volumes?](<../../06_Data_guides/volumes_076d91.md>).

### Avoid installing compute-scoped libraries

Installing libraries at the compute level creates environment drift across jobs. Instead, use `%pip install` in notebooks or define dependencies in an environment spec. This also makes classic workloads easier to migrate to serverless.
