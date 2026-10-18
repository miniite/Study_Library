---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/12_Permissions_by_resource_type"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Permissions by resource type

[← Troubleshoot automation failures](<11_Troubleshoot_automation_failures.md>) · [overview ↑](<_index.md>) · section 12/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Permissions for the PowerShell script

The **Contributor** role is a superset of the permissions required by the script in this article and is the simplest option. For least-privilege access, assign the roles required for the resource types in scope:

| Resource type | Role or required permissions |
| --- | --- |
| SQL Server on Azure Virtual Machines | **Virtual Machine Contributor** |
| Azure SQL Managed Instance | **SQL Managed Instance Contributor** |
| Azure SQL Database | **SQL DB Contributor** |
| Azure SQL Database elastic pools | **SQL Server Contributor** |
| Azure SQL Managed Instance pools | **Contributor**, or a custom role with `Microsoft.Sql/instancePools/read` and `Microsoft.Sql/instancePools/write` |
| SQL Server enabled by Azure Arc | **Azure Connected Machine Resource Administrator** |
| Reading and enumerating subscriptions and resources | **Reader**, unless another assigned role grants the required read permissions |

### Permissions for Azure Policy

The identity that runs `deployment.ps1` needs permission to create policy definitions at the selected management group and to create policy assignments, remediation tasks, managed identities, and role assignments at the assignment scope. If it can't create role assignments, assign the required roles to the policy assignment's managed identity before you start remediation, and run `deployment.ps1` with `-SkipManagedIdentityRoleAssignment`.

By default, `deployment.ps1` creates a system-assigned managed identity for the policy assignment and grants three roles at the assignment scope. The product-specific role depends on the selected policy sample:

| Policy sample | Product-specific role |
| --- | --- |
| SQL Server enabled by Azure Arc | **Azure Extension for SQL Server Deployment** |
| SQL Server on Azure Virtual Machines | **Virtual Machine Contributor** |
| Azure SQL Managed Instance | **SQL Managed Instance Contributor** |
| Azure SQL Database | **SQL DB Contributor** |

Each policy assignment identity also requires **Reader** and **Resource Policy Contributor**. The deployment script skips automatic role assignment only when you specify `-SkipManagedIdentityRoleAssignment`.

Before starting remediation, `start-remediation.ps1` checks the policy assignment identity for all three required roles. If a role is missing, the script stops. Assign the roles manually, or rerun the remediation script with `-GrantMissingPermissions` from an identity that can create role assignments at the assignment scope.

## Related content

- [Configure SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/manage-configuration)
- [Change the license model for a SQL virtual machine in Azure](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/licensing-model-azure-hybrid-benefit-ahb-change)
- [Azure Hybrid Benefit for Azure SQL Database and SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/azure-hybrid-benefit)
