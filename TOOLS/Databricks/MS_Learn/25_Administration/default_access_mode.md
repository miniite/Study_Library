---
id: "TOOLS/Databricks/MS_Learn/25_Administration/default_access_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/default-access-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Default access mode for jobs compute

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/default-access-mode)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set a default access mode for compute resources in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/default-access-mode](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/default-access-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to set a default access mode for jobs compute in a workspace.

This setting applies to compute resources created using the Jobs API where the access mode isn't defined in the cluster definition (configured using the `job_clusters.new_cluster.data_security_mode` property). This situation is more prevalent in legacy jobs that were authored before access mode was introduced.

To define a default access mode:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click the **Security** tab.
3. Next to **Default access mode for jobs compute**, use the dropdown to select an access mode.

Important

Changing this setting updates the access mode for all jobs compute in the workspace that do not have an explicitly defined access mode. Altering this setting could cause breakages if the new access mode prevents workloads from running on the impacted compute resources.

## Best practices

If you have onboarded your workloads to Unity Catalog, Databricks recommends setting the value to **Standard** or **Dedicated**. See [Access modes](<../18_Compute/configure/_index.md>).

If you choose not to select a default access mode for your workspace, jobs compute with undefined access modes will default to **No isolation shared**, which allows multiple users to share the compute resource with no isolation between users.
