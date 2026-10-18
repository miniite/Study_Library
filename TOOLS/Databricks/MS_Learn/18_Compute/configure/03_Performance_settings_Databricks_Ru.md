---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/03_Performance_settings_Databricks_Ru"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Performance settings - Databricks Runtime versions

[← Performance settings](<02_Performance_settings.md>) · [Performance settings - Use Photon acceleration →](<04_Performance_settings_Use_Photon_ac.md>) · section 3/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Runtime is the set of core components that run on your compute. Select the runtime using the **Databricks Runtime Version** drop-down menu. For details on specific Databricks Runtime versions, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). All versions include Apache Spark. Databricks recommends the following:

- For all-purpose compute, use the most current version to ensure you have the latest optimizations and the most up-to-date compatibility between your code and preloaded packages.
- For job compute running operational workloads, consider using the Long Term Support (LTS) Databricks Runtime version. Using the LTS version will ensure you don't run into compatibility issues and can thoroughly test your workload before upgrading.
- For data science and machine learning use cases, consider Databricks Runtime ML version.
