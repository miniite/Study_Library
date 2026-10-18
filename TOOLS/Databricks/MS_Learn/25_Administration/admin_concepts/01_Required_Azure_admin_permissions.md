---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/01_Required_Azure_admin_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - Required Azure admin permissions

[← overview](<_index.md>) · [Databricks admin types →](<02_Databricks_admin_types.md>) · section 1/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure permissions required to work with Azure Databricks depend on whether you are creating a workspace or logging in to an existing workspace as an admin.

### Permissions required for workspace creation

To create a Azure Databricks workspace, you must be one of the following:

- A user with the **Azure Contributor** or **Owner** role at the subscription level.
- A user with a custom role definition that has the following list of permissions:
  - `Microsoft.Databricks/workspaces/*`
  - `Microsoft.Databricks/locations/operationStatuses/read`
  - `Microsoft.Resources/subscriptions/resourceGroups/read`
  - `Microsoft.Resources/subscriptions/resourceGroups/write`
  - `Microsoft.Databricks/accessConnectors/*`
  - `Microsoft.Compute/register/action`
  - `Microsoft.ManagedIdentity/register/action`
  - `Microsoft.Storage/register/action`
  - `Microsoft.Network/register/action`
  - `Microsoft.Resources/deployments/validate/action`
  - `Microsoft.Resources/deployments/write`
  - `Microsoft.Resources/deployments/read`

Note

The `Microsoft.Compute/register/action`, `Microsoft.ManagedIdentity/register/action`, `Microsoft.Storage/register/action`, `Microsoft.Network/register/action` permissions are not required if these providers are already registered in the subscription. See [Register resource provider](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types).

### Permissions required to log in as a workspace admin

If you have not yet been granted the workspace admin role in Azure Databricks, you can gain workspace admin access by logging in with one of the following Azure roles:

- A user with the **Azure Contributor** or **Owner** role at the subscription level.
- A user with a custom role definition that has the following permissions:
  - `Microsoft.Databricks/workspaces/*`
  - `Microsoft.Databricks/accessConnectors/*`

After logging in and gaining workspace admin access, these Azure roles are no longer required. You retain workspace admin access even if those Azure roles are removed. You do not need these Azure roles if the workspace admin role is assigned to by a workspace admin or account admin in your Azure Databricks account.
