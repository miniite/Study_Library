---
id: "TOOLS/Databricks/MS_Learn/25_Administration/usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cost management tools on Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides information about the cost controls and cost monitoring features available on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The articles in this section outline the available cost controls and cost monitoring features available on Databricks.

![Top spending usage dashboard](<../_media/top_spending_dashboard_ca8b10_4790eb.png>)

## Drill-down into costs with Governance Hub

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Account and workspace admins can view a consolidated overview of spend and cost drivers on the [Cost page](<cost.md>) in Governance Hub.

See [Governance Hub](<governance_hub.md>).

## Monitor costs with system tables

Your account's billing logs are stored in the `system.billing.usage` table in your account. These logs include granular details about the billable usage incurred by your account, including metadata about the specific resources used, custom tags applied to the resources, and details about the identity responsible for the usage.

For a guide on analyzing costs using system tables, see [Monitor costs using system tables](<system_tables_c4c93c/_index.md>).

## Attribute usage with tags

Use tags to accurately attribute Databricks usage to your organization's business units and teams for chargeback purposes. Tags are formatted as `key:value` pairs and can be added to compute resources in your account. Admins can also enforce the use of custom tags using compute policies.

These tags propogate to your account's billing records so you can accurately attribute costs to specific users, groups, and projects.

See [Use tags to attribute and track usage](<usage_detail_tags.md>).

### Tag serverless compute usage

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use serverless usage policies to add tags to serverless compute usage. When a user is assigned a serverless usage policy, their serverless usage is tagged with their serverless usage policy's tags. See [Attribute usage with serverless usage policies](<budget_policies.md>).

## Serverless overspend protection

To control long-running queries, serverless notebooks have a default execution timeout of 2.5 hours. Workspace admins can change this default in **Settings** > **Compute** by configuring the **Serverless interactive queries** setting. Users can override the timeout for a single notebook by configuring `spark.databricks.execution.timeout` in the notebook. See [Serverless overspend protection](<../18_Compute/notebooks.md#serverless-overspend-protection>).

## Create budgets

Create budgets and budget alerts to stay informed about usage across your account. You can set up budgets to either track account-wide spending, or apply filters to track the spending of specific teams, projects, or workspaces.

See [Create and monitor budgets](<budgets/_index.md>).

## Import cost management dashboards

Account admins can import cost management AI/BI dashboards to any Unity Catalog-enabled workspace in their account. Once imported, a dashboard can be customized and shared like any other AI/BI dashboard.

See [Usage dashboards](<usage_533a61.md>).

## Control costs by managing compute policies

You can use compute policies as a tool to control the type and size of compute resources certain users can create and access. See [Create and manage compute policies](<policies/_index.md>).
