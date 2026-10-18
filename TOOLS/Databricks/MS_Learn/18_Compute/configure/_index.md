---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/configure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The organization of this article assumes you are using the simple form compute UI. For an overview of the simple form updates, see [Use the simple form to manage compute](<../simple_form.md>).

This article explains the configuration settings available when creating a new all-purpose or job compute resource. Most users create compute resources using their assigned policies, which limits the configurable settings. If you don't see a particular setting in your UI, it's because the policy you've selected does not allow you to configure that setting.

For recommendations on configuring compute for your workload, see [Classic compute configuration best practices](<../cluster_config_best_practices/_index.md>).

![Simple compute form](<../../_media/simple_form_347c13_ee7398.png>)

The configurations and management tools described in this article apply to both all-purpose and job compute. For more considerations on configuring job compute, see [Configure compute for jobs](<../../07_Data_Engineering/compute.md>).

## Sections (read in order)

1. [Create a new all-purpose compute resource](<01_Create_a_new_all_purpose_compute_r.md>)
2. [Performance settings](<02_Performance_settings.md>)
3. [Performance settings - Databricks Runtime versions](<03_Performance_settings_Databricks_Ru.md>)
4. [Performance settings - Use Photon acceleration](<04_Performance_settings_Use_Photon_ac.md>)
5. [Performance settings - Worker node type](<05_Performance_settings_Worker_node_t.md>)
6. [Performance settings - Single-node compute](<06_Performance_settings_Single_node_c.md>)
7. [Performance settings - Enable autoscaling](<07_Performance_settings_Enable_autosc.md>)
8. [Performance settings - Advanced performance settings](<08_Performance_settings_Advanced_perf.md>)
9. [Tags](<09_Tags.md>)
10. [Advanced settings](<10_Advanced_settings.md>)
