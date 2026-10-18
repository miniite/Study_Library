---
id: "TOOLS/Databricks/MS_Learn/18_Compute/standard_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard compute requirements and limitations

**Learn page, split into 3 sections** · `limits-and-quotas` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about limitations and requirements for standard compute access mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page includes a list of requirements and limitations for standard compute. If you are using classic compute, Databricks recommends using standard access mode unless your workload is dependent on one of the limitations listed below.

Important

Init scripts and libraries have different support across access modes and Databricks Runtime versions. See [Where can init scripts be installed?](<../init_scripts.md#compatibility>) and [Compute-scoped libraries](<../libraries/_index.md>).

## Sections (read in order)

1. [Current standard compute limitations](<01_Current_standard_compute_limitatio.md>)
2. [Runtime-dependent limitations](<02_Runtime_dependent_limitations.md>)
3. [Spark configuration limitations](<03_Spark_configuration_limitations.md>)
