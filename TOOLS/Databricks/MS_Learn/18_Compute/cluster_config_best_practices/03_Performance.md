---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices/03_Performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices - Performance

[← Configuration hygiene](<02_Configuration_hygiene.md>) · [Compute sizing considerations →](<04_Compute_sizing_considerations.md>) · section 3/5 of [Classic compute configuration best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Assess whether you would benefit from Photon

Many workloads benefit from Photon, but it is most beneficial for SQL workloads and DataFrame operations involving complex transformations, such as joins, aggregations, and data scans on large tables. Workloads with frequent disk access, wide tables, or repeated data processing also see improved performance.

Simple batch ETL jobs that do not involve wide transformations or large data volumes may see minimal impact from enabling Photon, especially if queries typically complete in under two seconds.

### Use autoscaling

Configure autoscaling so that long-running tasks can dynamically add and remove worker nodes during job runs. See [Enable autoscaling](<../configure/_index.md>).

### Use instance pools to reduce start times

Instance pools reserve compute resources from your cloud provider. Pools decrease new cluster start time and ensure compute resource availability. See [Pool configuration reference](<../pools.md>).

## Cost optimization

### Use compute policies

Azure Databricks recommends using compute policies. Compute policies let you create preconfigured compute resources designed for specific purposes, such as personal compute, shared compute, power users, and jobs. Policies limit the decisions you need to make when configuring compute settings.

If you don't have access to policies, contact your workspace admin. See [Default policies and policy families](<../../25_Administration/policy_families.md>).

### Use spot instances

Configure spot instances for workloads that have lax latency requirements to optimize costs. See [Spot instances](<../configure/_index.md>).
