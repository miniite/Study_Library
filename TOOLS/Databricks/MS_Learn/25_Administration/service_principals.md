---
id: "TOOLS/Databricks/MS_Learn/25_Administration/service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service principals

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about using service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A service principal is a specialized identity in Azure Databricks designed for automation and programmatic access. Service principals provide secure, API-only access to Azure Databricks resources for automated tools, scripts, and CI/CD platforms, without relying on individual user credentials.

For how to manage service principals, see [Manage service principals](<manage_service_principals/_index.md>).

To act as a service principal you manage with OAuth on-behalf-of (OBO), for example to run commands with its identity without creating a secret, see [Authenticate as a service principal using OAuth OBO](<../23_Developers/oauth_m2m/_index.md>).

Note

This page assumes your workspace has identity federation enabled, which is the default for most workspaces. For information about legacy workspaces without identity federation, see [Legacy workspaces without identity federation](<users_groups/_index.md>).

## What is a service principal?

Service principals give automated tools and scripts API-only access to Azure Databricks resources, providing greater security than using user accounts. You can grant and restrict a service principal's access to resources in the same way as you can an Azure Databricks user. For example, you can grant a service principal the account admin or workspace admin role, grant access to data using Unity Catalog, or add a service principal as a member to a group.

You can grant Azure Databricks users, service principals, and groups permissions to use a service principal. This allows users to run jobs as the service principal, instead of as their identity, which prevents jobs from failing if a user leaves your organization or a group is modified.

### Databricks and Microsoft Entra ID service principals

Service principals can either be Azure Databricks managed service principals or Microsoft Entra ID managed service principals.

Azure Databricks managed service principals can authenticate to Azure Databricks using Databricks OAuth authentication and personal access tokens. Microsoft Entra ID managed service principals can authenticate to Azure Databricks using Databricks OAuth authentication and Microsoft Entra ID tokens. For more information on authentication for service principals, see [Manage tokens for a service principal](<manage_service_principals/_index.md>).

Azure Databricks managed service principals are managed directly within Azure Databricks. Microsoft Entra ID managed service principals are managed in Microsoft Entra ID, which requires additional permissions. Databricks recommends that you use Azure Databricks managed service principals for Azure Databricks automation and that you use Microsoft Entra ID managed service principals in cases where you must authenticate with Azure Databricks and other Azure resources at the same time.

To create a Azure Databricks managed service principal, skip this section and continue reading with [Who can manage and use service principals?](#manage-sp-permissions).

To use Microsoft Entra ID managed service principals in Azure Databricks, an admin user must create a Microsoft Entra ID application in Azure. To create a Microsoft Entra ID managed service principal, see [Authenticate with Microsoft Entra service principals](<../23_Developers/azure_sp/_index.md>).

## Common use cases

Service principals are ideal for automation scenarios like the following, where you need secure, reliable programmatic access to Databricks resources:

| Use case | Example |
| --- | --- |
| CI/CD pipelines | Deploy notebooks, libraries, and configurations automatically as part of your continuous integration and deployment workflows. |
| Scheduled jobs | Run ETL pipelines, data processing jobs, and automated reports on a schedule without depending on individual user accounts. |
| Cross-system integrations | Connect external applications and services to Databricks for data ingestion, transformation, or analytics. |
| Automated testing | Execute integration tests and validate data pipelines as part of your testing framework. |
| Infrastructure as code | Provision and manage Databricks resources using tools like Terraform, ARM templates, or Declarative Automation Bundles. |

## Who can manage and use service principals?

To manage service principals in Azure Databricks, you must have one of the following roles:

| Role | Capabilities |
| --- | --- |
| Account admins | - Add service principals to the account and assign them admin roles. - Assign service principals to workspaces. - Automatically have service principal manager role on all service principals in the account. |
| Workspace admins | - Add service principals to an Azure Databricks workspace. - Assign them the workspace admin role. - Manage access to objects and functionality in the workspace. - Automatically have service principal manager role on service principals they create. |
| Service principal managers | - Manage roles on a service principal. - Assign the service principal manager role to other users. |
| Service principal users | - Run jobs as the service principal, using its identity instead of the job owner's identity. |

Note

- The creator of a service principal automatically becomes the service principal manager.
- Users with the service principal manager role do not inherit the service principal user role. If you want to use the service principal to execute jobs, you need to explicitly assign yourself the service principal user role, even after creating the service principal.
- When the `RestrictWorkspaceAdmins` setting is set to `ALLOW ALL`, workspace admins can create tokens on behalf of any service principal in their workspace. See [Restrict workspace admins](<restrict_workspace_admins.md>).

For information on how to grant the service principal manager and user roles, see [Roles for managing service principals](<service_principal_acl/_index.md>).

## Sync service principals to your Azure Databricks account from your Microsoft Entra ID tenant

You can sync Microsoft Entra ID service principals automatically from your Microsoft Entra ID tenant to your Azure Databricks account using automatic identity management. Databricks uses Microsoft Entra ID as the source, so any changes to users or group memberships are respected in Azure Databricks. See [Automatic identity management](<automatic_identity_management/_index.md>).

SCIM provisioning does not support syncing service principals.

## System and application service principals

System and application service principals are Azure Databricks-managed service principals that represent internal Azure Databricks services. Unlike service principals that you create and manage, system service principals are created and managed by Azure Databricks automatically. Their lifecycle is tied to a Azure Databricks resource such as an account or metastore, and they do not require admin management.

System and application service principals can only be used indirectly through Azure Databricks platform features such as predictive optimization and scheduled dashboard refresh. You cannot create, modify, or impersonate a system or application service principal.

You might see system and application service principals in system logs when Azure Databricks performs background operations.

## Additional resources

- [Manage service principals](<manage_service_principals/_index.md>) - Create and manage service principals
- [Service principal access control](<service_principal_acl/_index.md>) - Grant manager and user roles
- [Authentication for Databricks automation](<../23_Developers/auth.md>) - Authentication methods for service principals
- [Manage identities](<users_groups/_index.md>) - Overview of identity management in Databricks
- [Automatic identity management](<automatic_identity_management/_index.md>) - Sync service principals from Microsoft Entra ID

- [Azure service principals](<../23_Developers/azure_sp/_index.md>) - Create Microsoft Entra ID service principals
