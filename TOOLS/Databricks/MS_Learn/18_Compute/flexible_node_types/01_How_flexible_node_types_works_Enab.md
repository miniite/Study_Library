---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_types/01_How_flexible_node_types_works_Enab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve compute launch reliability using flexible node types - How flexible node types works + Enable flexible node types in your workspace

[← overview](<_index.md>) · [Specify a custom fallback list →](<02_Specify_a_custom_fallback_list.md>) · section 1/4 of [Improve compute launch reliability using flexible node types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use flexible node types to improve classic compute launch reliability and reduce compute costs through intelligent instance type fallback.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## How flexible node types works

When you launch a compute resource, your cloud provider sometimes runs out of capacity for your specified instance type. This results in a stockout error:

`CLOUD_PROVIDER_RESOURCE_STOCKOUT`

While these errors are more common for spot instances, they can occur for on-demand instances as well.

With flexible node types enabled, Azure Databricks automatically generates or uses your specified fallback list of compatible instance types. If your preferred instance type is unavailable, Azure Databricks attempts to acquire these backup instance types instead of failing immediately.

Workspace admins can enable flexible node types in their workspace admin settings. When enabled, all new classic compute resources automatically fall back to alternate node types. Existing all-purpose compute resources are not affected. See [How are existing workloads affected?](#existing-workloads).

To enable flexible node types in a workspace:

1. As a workspace admin, go to the [settings page](<../../25_Administration/admin_concepts/_index.md>).
2. Click the **Compute** tab.
3. Toggle the **Enable auto flexible node types** setting:
   - **Enabled**: All new classic compute resources automatically use flexible node types unless explicitly disabled.
   - **Disabled**: Classic compute resources only use flexible node types if you explicitly configure `node_type_flexibility` in the compute resource configuration.

If this setting is disabled, users can still configure flexible node types for individual compute resources by explicitly configuring the `worker_node_type_flexibility` or `driver_node_type_flexibility` fields with custom fallback lists. To prevent users from configuring these fields, workspace admins can use compute policies. See [Flexible node type policy examples](<../../25_Administration/policy_definition/03_Supported_attributes.md#flexible-node-types>).
