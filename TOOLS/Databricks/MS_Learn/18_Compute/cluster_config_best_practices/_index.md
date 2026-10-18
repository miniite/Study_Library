---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_config_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute configuration best practices

**Learn page, split into 5 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn best practices for configuring Azure Databricks classic compute, including access mode, runtime version, configuration hygiene, performance, and sizing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page outlines best practices for configuring classic compute resources. For most new workloads, Databricks recommends using serverless compute, which requires no configuration. If your workload isn't supported on serverless compute (see [Serverless limitations](<../limitations/_index.md>)), use the following best practices to configure a classic compute resource.

Note

Structured Streaming workflows have specific configuration recommendations. See [Production considerations for Structured Streaming](<../../07_Data_Engineering/production_5d6866/_index.md>).

## Sections (read in order)

1. [Access mode](<01_Access_mode.md>)
2. [Configuration hygiene](<02_Configuration_hygiene.md>)
3. [Performance](<03_Performance.md>)
4. [Compute sizing considerations](<04_Compute_sizing_considerations.md>)
5. [Compute configuration examples](<05_Compute_configuration_examples.md>)
