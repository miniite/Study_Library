---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_79a101/03_3_Monitor_and_control_cost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for cost optimization - 3. Monitor and control cost

[← 2. Dynamically allocate resources](<02_2_Dynamically_allocate_resources.md>) · [4. Design cost-effective workloads →](<04_4_Design_cost_effective_workloads.md>) · section 3/4 of [Best practices for cost optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Best practices for cost optimization on Azure Databricks: choose optimal resources, dynamically allocate and scale compute, monitor spend, and design cost-effective workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cost management in Databricks is a critical aspect of optimizing cloud spending while maintaining performance. The process can be broken down into three key areas:

- Setup
- Monitoring
- Management

The following best practices cover these three areas.

### Setup tagging for cost attribution

To monitor costs in general and to accurately attribute Databricks usage to your organization's business units and teams (for example, for chargebacks in your organization), you can [tag workspaces, clusters, SQL warehouses, and pools](<../../25_Administration/usage_detail_tags.md>).

In the setup phase, organizations should implement effective tagging practices. This involves creating tag naming conventions across the organization. It is important to use both general tags that attribute usage to specific user groups and more granular tags that provide highly specific insights, for example based on roles, products, or services.

Start tagging from the very beginning of using Databricks. In addition to the [default tags set by Databricks](<../../25_Administration/usage_detail_tags.md#default-tags>), as a minimum, set up the custom tags `_Business Units_` and `_Projects_` and populate them for your specific organization. If you need to differentiate between development, quality assurance, and production costs, consider adding the tag `Environment` to workspaces and compute resources.

The tags propagate both to usage logs and to [cloud provider resources](<../../25_Administration/usage_detail_tags.md#tag-propagation>) for cost analysis. Total costs include [Databricks Units (DBUs)](<../../02_What_is_Databricks/concepts/01_Accounts_and_workspaces.md#billing-databricks-units-dbus>) plus virtual machine, disk, and associated network costs. Note that for serverless services, the DBU cost already includes the virtual machine costs.

Since adding tags only affects future usage, it is better to start with a more detailed tagging structure. It is always possible to ignore tags if practical use over time shows that they have no impact on cost understanding and attribution. But missing tags can't be added to past events.

### Set up budgets and alerts to enable monitoring of account spending

[Budgets](<../../25_Administration/budgets/_index.md>) allow you to monitor usage across your entire account. They provide a way to set financial targets and allow you to track either account-wide spending or apply filters to track the spending of specific teams, projects or workspaces. If your account uses serverless compute, be sure to use usage policies to attribute your account's serverless usage. See [Attribute serverless usage with usage policies](<../../25_Administration/budget_policies.md>).

It is recommended that you [set up email notifications](<../../25_Administration/budgets/_index.md>) when the monthly budget is reached to avoid unexpected overspends.

### Monitor costs to align spending with expectations

Cost observability dashboards help to visualize spending patterns, and usage policies help attribute serverless compute usage to specific users, groups, or projects, enabling more accurate cost allocation. To stay on top of spending, Databricks offers a range of tools and features to track and analyze costs:

- **Monitor usage in the account console**: Databricks offers [cost management AI/BI dashboards](<../../25_Administration/usage_533a61.md>) in the account console, that can be imported by account admins to any Unity Catalog-enabled workspace in their account. This allows you to monitor either the account usage or a single workspace usage.
- **Use budgets to monitor account spending**: [Budgets](<../../25_Administration/budgets/_index.md>) enable you to monitor usage across your account.  
  Usage policies can be used to [attribute serverless usage](<../../25_Administration/budget_policies.md>) by applying tags to any serverless compute activity incurred by a user assigned to the policy.
- **Monitor and manage OpenSharing egress costs**: Unlike other data sharing platforms, OpenSharing does not require data replication. This model has many advantages, but it means that your cloud vendor may charge data egress fees when you share data across clouds or regions. See [Monitor and manage OpenSharing egress costs (for providers)](<../../10_Data_sharing/manage_egress.md>) to monitor and manage egress charges.
- **Monitor costs using system tables**: The system table `system.billing.usage` allows to [monitor costs](<../../25_Administration/system_tables_c4c93c/_index.md>). Custom tags applied to workspaces and compute resources are propagated to this system table. You can monitor [the costs of serverless compute](https://learn.microsoft.com/en-us/admin/system-tables/serverless-billing), [job costs](<../../25_Administration/jobs_cost/_index.md>), and [model serving costs](<../../25_Administration/model_serving_cost.md>).

- **Monitor costs using the Azure Cost Manager**: [Cost Analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis) is a tool for analyzing costs on Azure. The tags of Azure Databricks resources are available in this tool for detailed analysis.

### Manage costs to align usage with organizational needs

Cost management goes beyond technical implementation to include broader organisational strategies:

- Develop and schedule a housekeeping job to (incrementally) apply or clean up tags. The job needs to be resilient to not get interrupted by issues of single resources. All changes should be written to an audit log.
- Conduct regular cost audits to review all active resources, their spend and their alignment with organisational needs. Sharing monthly cost reports helps track consumption increases and anomalies, and encourages proactive cost management across all teams.
- Optimize resource allocation through strategies such as autoscaling and auto-termination, which dynamically allocate resources based on workload requirements; see the other best practices in this chapter.
- Educate teams on the cost implications of their resource usage and trained on best practices for cost optimisation.
- Use [compute policies](<../../25_Administration/policies/_index.md>) as a tool to control the type and size of compute resources certain users can create and access.

Overall, cost optimisation needs to be seen as an ongoing process and strategies need to be revisited regularly in the event of scaling, new projects or unexpected cost spikes. Use both Databricks' native cost management capabilities and third-party tools for comprehensive control and optimisation.
