---
id: "TOOLS/Databricks/MS_Learn/25_Administration/personal_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/personal-compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage the Personal Compute policy

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/personal-compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the personal compute default policy works and how to enable it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/personal-compute](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/personal-compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Personal Compute is an Azure Databricks-managed [policy](<policies/_index.md>) available, by default, on all Azure Databricks workspaces. Granting users access to this policy enables them to create single-machine compute resources in Azure Databricks for their individual use. Users can create a personal compute resource quickly using shortcuts in either a notebook or the Compute page.

With the Personal Compute policy, administrators have a simple way to grant limited classic compute creation privileges. This removes the need for admins to grant users general compute privileges or to manually create compute resources. This default policy also serves as an example policy for admins to clone and modify as needed, allowing them to set up appropriate compute governance patterns for their community of users.

By default, all users in an Azure Databricks account have access to the Personal Compute default policy. This can be [changed by administrators](#manage-policy).

## Personal Compute policy details

When a user has access to the Personal Compute policy, they can create Personal Compute resources from either the [Compute](<../18_Compute/configure/_index.md>) page or a [notebook](<../18_Compute/clusters_manage/_index.md>). Personal Compute resources are all-purpose computes (priced according to [all-purpose compute pricing](https://www.databricks.com/product/pricing/datascience-ml)) with the following properties:

- Personal Compute resources are [single-node compute resources](<../18_Compute/configure/_index.md>), meaning they have no workers and Spark running in local mode.
- The runtime is set to use the latest version of the Databricks Runtime for Machine Learning.
- **Auto** [access mode](<../18_Compute/configure/_index.md>), which defaults to **Dedicated** due to the ML runtime.
- Both standard instances and GPU-enabled instances are available.
- [Auto-termination](<../18_Compute/clusters_manage/03_Terminate_a_compute.md#automatic-termination>) is set at 72 hours.

No limit is set on the maximum number of Personal Compute resources that individual users can create.

## Managing access to the Personal Compute policy

Workspace admins can manage access to the Personal Compute policy on individual workspaces using the [policies UI](<policies/_index.md>).

Account admins can enable or disable access to the Personal Compute policy for all users in an account using the Personal Compute account setting.

1. From the account console, click ![User Settings Icon](<../_media/user_settings_icon_5810a7_0f23ce.png>) **Settings**.
2. Click the **Feature enablement** tab.
3. Enable the **Personal Compute** setting to give all users in the account access to the Personal Compute policy. Or, switch the setting to **Delegate** if you want to policy to be managed at the workspace level.

## Customize the Personal Compute policy

Workspace admins can override or add policy rules for most Personal Compute settings.

Note

Workspace admins can't edit the Personal Compute policy name, cluster type, cluster mode, or access mode.

To customize a workspace's Personal Compute policy:

1. Click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
2. Click the **Policies** tab.
3. Select the **Personal Compute** policy.
4. Click **Edit**.
5. In the **Definitions** section, edit or add definitions.
