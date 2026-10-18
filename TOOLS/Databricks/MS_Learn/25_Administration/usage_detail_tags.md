---
id: "TOOLS/Databricks/MS_Learn/25_Administration/usage_detail_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage-detail-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use tags to attribute and track usage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage-detail-tags)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add custom tags to resources to monitor cost and accurately attribute Azure Databricks usage to your organization's business units and teams (for example, for chargebacks).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage-detail-tags](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage-detail-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to use tags to attribute compute usage to specific workspaces, teams, projects, or users to support cost tracking and budgeting.

Account and workspace admins can see how much spend is tagged on the [Cost page](<cost.md>) in Governance Hub.

There are two types of tags:

- Default tags: Automatically applied by Databricks to cloud-deployed resources. These provide basic metadata like vendor, cluster ID, and creator.
- Custom tags: User-defined tags that you can add to compute resources and serverless workloads. These allow for granular tracking, reporting, and budgeting.

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.

## Default tags

Azure Databricks automatically adds default tags to compute resources it deploys in your cloud account. These tags attribute the usage to Databricks and provide basic information about the resource, such as its name, ID, and creator.

The default tags automatically propagate to detailed [cost analysis reports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis) that you can access in the Azure portal.

Here is a cost analysis invoice details report in the Azure portal that details cost by `clusterid` tag over a one-month period:

![Cost analysis by cluster ID](<../_media/tag_cost_analysis_clusterid_61c18b_b6b4d4.png>)

### Default tag keys and values

Azure Databricks applies default tags to compute resources. The exact tag keys depend on the resource type.

#### All-purpose and jobs compute

Azure Databricks adds the following default tags to classic all-purpose and jobs compute:

| Tag key | Value |
| --- | --- |
| `Vendor` | Constant value: `Databricks` |
| `ClusterId` | Azure Databricks internal ID of the cluster |
| `ClusterName` | Name of the cluster |
| `Creator` | Username (email address) of the user who created the cluster |
| `RunName` | Job name (only propagates on jobs compute). If you use the Jobs API 2.0, this is equivalent to `run_name`. In Jobs API 2.1, it is the `task_key`. |
| `JobId` | Job ID (only propagates on jobs compute) |

Compute used by data profiling includes these additional tags:

| Tag key | Value |
| --- | --- |
| `LakehouseMonitoring` | true |
| `LakehouseMonitoringTableId` | ID of the monitored table |
| `LakehouseMonitoringWorkspaceId` | ID of the workspace where the monitor was created |
| `LakehouseMonitoringMetastoreId` | ID of the metastore where the monitored table exists |

#### SQL warehouses

Azure Databricks adds the following default tags to SQL warehouses.

| Tag key | Value |
| --- | --- |
| `Vendor` | Constant value: `Databricks` |
| `ClusterId` | Azure Databricks internal ID of the underlying cluster |
| `SqlEndpointId` | Azure Databricks internal ID of the SQL warehouse |
| `Creator` | Username (email address) of the user who created the warehouse |

#### Pools

Azure Databricks adds the following default tags to pools and the compute resources created by pools.

| Tag key | Value |
| --- | --- |
| `Vendor` | Constant value: `Databricks` |
| `DatabricksInstancePoolCreatorId` | Azure Databricks internal ID of the user who created the pool |
| `DatabricksInstancePoolId` | Azure Databricks internal ID of the pool |

## Custom tags

Custom tags let you attribute compute usage to specific teams, projects, or cost centers with more granularity than default tags. These tags are applied by users or admins and propagate to both your account's usage logs and applicable cloud resources. These tags are also used to create and monitor budgets in your Azure Databricks account.

### Supported resources for custom tags

| Object | Tagging interface (UI) | Tagging interface (API) |
| --- | --- | --- |
| Workspace | [Azure Portal](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) | [Azure Resources API](https://learn.microsoft.com/en-us/rest/api/resources/tags) |
| Pool | Pools UI in the Azure Databricks workspace | [Instance Pool API](https://docs.databricks.com/api/workspace/instancepools) |
| All-purpose and job compute | Compute UI in the Azure Databricks workspace | [Clusters API](https://docs.databricks.com/api/workspace/clusters) |
| SQL warehouse | SQL warehouse UI in the Azure Databricks workspace | [Warehouses API](https://docs.databricks.com/api/workspace/warehouses) |
| Database instance | Database instance UI in the Azure Databricks workspace | [Database instances API](https://docs.databricks.com/api/database/v1/database-instance) |
| Lakebase Autoscaling project | Lakebase App in the Azure Databricks workspace | [Postgres API](https://docs.databricks.com/api/postgres/v1/postgres) |

### Tag serverless compute workloads

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

To attribute serverless compute usage to users, groups, or projects, you can use serverless usage policies. When a user is assigned a serverless usage policy, their serverless usage is automatically tagged with their policy's custom tags. Serverless usage policies can be applied to serverless notebooks, jobs, pipelines, and model serving endpoints.

Note

Serverless compute usage is logged in your account's [billable usage system table](<billing/_index.md>). The legacy [DBU usage reports](<usage_533a61.md>) do not include serverless usage or serverless usage policy tags.

See [Attribute usage with serverless usage policies](<budget_policies.md>).

## Tag propagation

Workspace, pool, and cluster tags are aggregated by Azure Databricks and propagated to Azure VMs for [cost analysis reporting](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis). But pool and cluster tags are propagated differently from each other.

Workspace and pool tags are aggregated and assigned as resource tags of the Azure VMs that host the pools.

Workspace and cluster tags are aggregated and assigned as resource tags of the Azure VMs that host the clusters.

When clusters are created from pools, only workspace tags and pool tags are propagated to the VMs. Cluster tags are not propagated, in order to preserve pool cluster startup performance.

### Tag conflict resolution

When a custom tag (workspace, cluster, or pool tag) has the same key name as a Azure Databricks default tag, the custom tag is automatically prefixed with `x_` during propagation. The default Azure Databricks tag retains its original key name.

For example, Azure Databricks applies a default cluster tag `vendor = Databricks` to all clusters. If you add a custom workspace tag `vendor = Azure Databricks`, this conflicts with the default `vendor` tag. When propagated to Azure, the custom workspace tag becomes `x_vendor = Azure Databricks`, while the default Azure Databricks tag remains as `vendor = Databricks`.

Warning

Conflicting custom tags added through compute policies do not resolve, causing the cluster or pool to fail with an invalid settings error. Ensure your compute policies do not add any conflicting tag names.

### Tag enforcement

To enforce the use of specific custom tags, you can use compute policies. See [Custom tag enforcement](<policy_definition/_index.md>). To enforce custom tags on serverless compute workloads, use [serverless usage policies](<budget_policies.md>).

## Limitations

- It can take up to one hour for custom workspace tags to propagate to Azure Databricks after any change.
- No more than 50 tags can be assigned to an Azure resource. If the overall count of aggregated tags exceeds this limit, `x_`-prefixed tags are evaluated in alphabetical order and those that exceed the limit are ignored. If all `x_`-prefixed tags are ignored and the count is till over the limit, the remaining tags are evaluated in alphabetical order and those that exceed the limit are ignored.
- Tag keys and values can only contain letters, spaces, numbers, or the characters `+`, `-`, `=`, `.`, `_`, `:`, `/`, `@`. Tags containing other characters are invalid. These character restrictions are set by Azure Resource Manager.
- If you change tag key names or values, these changes apply only after cluster restart or pool expansion.
- If the cluster's custom tags conflict with a pool's custom tags, the cluster can't be created.
- Newly added, modified, or deleted workspace tags do not automatically propagate to existing compute resources. To get new tags to propagate, open the compute resource's details page, click **Edit**, and then **Confirm and restart**.
