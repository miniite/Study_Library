---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/08_Enforce_pay_as_you_go_licensing_wi"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Enforce pay-as-you-go licensing with Azure Policy

[← Schedule recurring pay-as-you-go transitions with PowerShell](<07_Schedule_recurring_pay_as_you_go_t.md>) · [Validate the pay-as-you-go transition →](<09_Validate_the_pay_as_you_go_transit.md>) · section 8/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use a resource-specific Azure Policy sample to enforce pay-as-you-go licensing continuously and remediate configuration drift. Each sample contains a policy definition, a deployment script, and a remediation script.

> **Warning**
> A policy assignment can change every matching resource in its scope. Start with a narrowly scoped test subscription, and select only the current license types that you intend to replace.

The following table links the policy package and deployment script for each resource:

| Resource | Policy package | Deployment script |
| --- | --- | --- |
| SQL Server enabled by Azure Arc | [Arc-enabled SQL Server license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-arc-enabled-sql-server/compliance/arc-sql-license-type-compliance) | [`deployment.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/azure-arc-enabled-sql-server/compliance/arc-sql-license-type-compliance/scripts/deployment.ps1) |
| SQL Server on Azure Virtual Machines | [SQL Server on Azure VMs license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/sql-vm/sql-iaas-license-type-compliance) | [`deployment.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/sql-vm/sql-iaas-license-type-compliance/scripts/deployment.ps1) |
| Azure SQL Managed Instance | [SQL Managed Instance license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-sql-db-managed-instance/sql-mi-license-type-compliance) | [`deployment.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/azure-sql-db-managed-instance/sql-mi-license-type-compliance/scripts/deployment.ps1) |
| Azure SQL Database | [Azure SQL Database license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-sql-db/sql-paas-license-type-compliance) | [`deployment.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/azure-sql-db/sql-paas-license-type-compliance/scripts/deployment.ps1) |

Use the values and roles for the selected resource type:

| Resource | Pay-as-you-go target value | Source values that you can overwrite | Primary required role | Important limitation |
| --- | --- | --- | --- | --- |
| SQL Server enabled by Azure Arc | `PAYG` | `Paid`; the portal definition also supports `LicenseOnly` | **Azure Extension for SQL Server Deployment** | The assignment applies one target to all matching hosts and isn't edition-aware. Scope mixed estates separately. |
| SQL Server on Azure Virtual Machines | `PAYG` | `AHUB`, `DR` | **Virtual Machine Contributor** | The target must meet Azure Hybrid Benefit or passive high-availability or disaster-recovery (HA/DR) licensing conditions. |
| Azure SQL Managed Instance | `LicenseIncluded` | `BasePrice`, `HybridFailoverRights` | **SQL Managed Instance Contributor** | `HybridFailoverRights` sets `licenseType` to `BasePrice` and `hybridSecondaryUsage` to `Passive`. |
| Azure SQL Database | `LicenseIncluded` | `BasePrice` | **SQL DB Contributor** | The policy excludes `master` and Basic databases. Azure SQL Database supports license type changes only for provisioned vCore databases, so exclude or exempt other database transaction unit (DTU)-based and serverless databases from the assignment. |

Each assignment also needs **Reader** and **Resource Policy Contributor**. The deployment scripts grant the required roles when the signed-in identity has permission to create role assignments. Use `-GrantMissingPermissions` with the remediation script to check and add missing roles.

The SQL VM, SQL Managed Instance, and SQL Database deployment scripts prompt for confirmation when the target value requires a licensing attestation. Use `-SkipLicenseConfirmation` only in an automated pipeline where the operator has already confirmed eligibility and accepts responsibility for compliance.

For Arc-enabled SQL Server, a `PAYG` policy also configures recurring billing consent. The consent remains on the extension if a later assignment changes the license type away from `PAYG`.

The policy packages use a shared deployment flow:

1. Download the package's `policy` and `scripts` folders by following its README instructions.
1. Sign in to the tenant that contains the assignment scope:

   ```powershell
   Connect-AzAccount -TenantId "<tenant-id>"
   ```

1. From the downloaded package folder, deploy the definition and assignment. Use the pay-as-you-go target value for your resource type from the preceding table. The following example assigns the policy at subscription scope:

   ```powershell
   .\scripts\deployment.ps1 `
       -SubscriptionId "<subscription-id>" `
       -TargetLicenseType "<pay-as-you-go-value>"
   ```

   If you omit `-SubscriptionId`, the script uses management group scope. Review the package defaults before you run the deployment.

1. Confirm that the policy assignment has a system-assigned managed identity and the required roles at the assignment scope.
1. Start remediation for existing noncompliant resources:

   ```powershell
   .\scripts\start-remediation.ps1 `
       -SubscriptionId "<subscription-id>" `
          -TargetLicenseType "<pay-as-you-go-value>" `
       -GrantMissingPermissions
   ```

1. In Azure Policy, review the assignment's compliance results and remediation task. Then confirm the license type on the remediated resources.
