---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/09_Tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Tags

[← Performance settings - Advanced performance settings](<08_Performance_settings_Advanced_perf.md>) · [Advanced settings →](<10_Advanced_settings.md>) · section 9/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tags allow you to easily monitor the cost of compute resources used by various groups in your organization. Specify tags as key-value pairs when you create compute, and Azure Databricks applies these tags to cloud resources like VMs and disk volumes, as well as the Databricks usage logs.

For compute launched from pools, the custom tags are only applied to DBU usage reports and do not propagate to cloud resources.

For detailed information about how pool and compute tag types work together, see [Use tags to attribute and track usage](<../../25_Administration/usage_detail_tags.md>)

To add tags to your compute resource:

1. In the **Tags** section, add a key-value pair for each custom tag.
2. Click **Add**.
