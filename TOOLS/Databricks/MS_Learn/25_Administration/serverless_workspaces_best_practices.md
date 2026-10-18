---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_workspaces_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless workspaces

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces-best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Best practices for serverless Azure Databricks workspaces: use cases, cost management, security, and platform requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces-best-practices](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These best practices help you create, manage, and secure serverless workspaces, covering use cases, cost management, security, and platform requirements.

## What are serverless workspaces?

Serverless workspaces are lightweight, fast-to-deploy environments that support only serverless compute. They can be provisioned through the account console, API, or Terraform. See [Create a serverless workspace](<serverless_workspaces.md>).

Note

Serverless workspaces always use default storage for the root storage of the workspace, as compared to workspaces with classic compute enabled that use a customer-owned cloud storage bucket.

## Common use cases for serverless workspaces

- **Analysis-driven workspaces**: Ideal for data analysis or visualization workflows that use AI/BI dashboards, Genie, Databricks Apps, serverless SQL warehouses, or notebooks, without needing classic compute resources.
- **Fully serverless workloads**: Organizations that rely exclusively on serverless compute can eliminate the overhead of classic compute by using serverless workspaces as their default environment.
- **Composable environments**: Serverless workspaces can easily be created and destroyed, making them well-suited for short-lived use cases such as internal training, testing new Azure Databricks features, or onboarding new teams.
- **Deploy workspaces without cloud permissions**: Databricks account admins who lack the cloud permissions required to provision classic workspaces can still deploy serverless workspaces. Admins can manage the workspace without relying on external cloud infrastructure.

## General best practices

- **Review serverless compute best practices**: See [Best practices for serverless compute](<../18_Compute/best_practices/_index.md>) for detailed guidance.
- **Set up budgets**: To maintain visibility into costs within serverless workspaces, set up budgets. You can define budgets for individual serverless workspaces and specific tags. See [Create and monitor budgets](<budgets/_index.md>). To granularly attribute workload costs, set up serverless usage policies. See [Attribute usage with serverless usage policies](<budget_policies.md>).
- **Review serverless compute limitations**: Before migrating workloads to a serverless workspace, review the current serverless compute limitations to ensure compatibility with your use case. See [Serverless compute limitations](<../18_Compute/limitations/_index.md>).

## Best practices for default storage

- **Use default storage for simplified data management**: Serverless workspaces support creating catalogs backed by default storage, working with default storage does not require separate storage credentials or external locations. This is ideal for environments where cloud infrastructure cannot be provisioned or managed by Azure Databricks admins.
- **Use default storage for OpenSharing between Azure Databricks customers**: When sharing data between Azure Databricks accounts using OpenSharing, default storage can be used as the underlying storage layer. This eliminates the need to configure customer-managed storage with custom network access policies.
- **Review default storage limitations**: Before migrating data to default storage, review the current limitations to ensure compatibility with your use case. See [default storage limitations](<default_storage.md#limitations>).

## Security best practices

- **Review general security best practices**: For an overview of platform-wide security best practices, see [Security Best Practices on the Azure Databricks Security & Trust Center](https://www.databricks.com/trust/security-features/best-practices).
- **Implement ingress controls for workspace access**: Use IP access lists to restrict access to your serverless workspace to specific IP addresses. See [Manage IP access lists](<../26_Security_compliance/ip_access_list.md>).

- **Implement egress controls with network policies**: Serverless workspaces eliminate the need for customer-managed networking. Instead, compute egress can be centrally controlled using Azure Databricks network policies. See [Manage network policies for serverless egress control](<../26_Security_compliance/manage_network_policies/_index.md>).

  For instructions on how to connect to resources in your private network, see [Configure private connectivity to resources in your VNet](<../26_Security_compliance/pl_to_internal_network.md>).

- **Configure a customer-managed key (CMK) for serverless workspaces**: During or after workspace creation, you can specify a customer-managed key to encrypt managed services data. In addition to managed services, this key also encrypts data in the workspace-specific catalog and workspace root storage backed by default storage. Only the managed services key is applicable for serverless workspaces. See [Enable customer-managed keys for managed services](<../26_Security_compliance/customer_managed_key_managed_services_azure/_index.md>).
