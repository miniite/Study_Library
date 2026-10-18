---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/03_Review_supported_resources_and_lic"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Review supported resources and license values

[← Choose an automation method](<02_Choose_an_automation_method.md>) · [Understand how the PowerShell script works →](<04_Understand_how_the_PowerShell_scri.md>) · section 3/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The procedures in this article set `-TargetLicenseType` to `PAYG`. The script translates this value to the pay-as-you-go value required by each resource provider. The source values show common license configurations that the transition can replace.

| Resource | Pay-as-you-go target value | Common source values | Supported by the script | Azure Policy sample |
| --- | --- | --- | --- | --- |
| SQL Server enabled by Azure Arc | `PAYG` | `Paid`, `LicenseOnly` | Yes | [Arc-enabled SQL Server license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-arc-enabled-sql-server/compliance/arc-sql-license-type-compliance) |
| SQL Server on Azure Virtual Machines | `PAYG` | `AHUB` | Yes | [SQL Server on Azure VMs license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/sql-vm/sql-iaas-license-type-compliance) |
| Azure SQL Database and elastic pools | `LicenseIncluded` | `BasePrice` | Yes | [Azure SQL Database license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-sql-db/sql-paas-license-type-compliance) |
| Azure SQL Managed Instance and instance pools | `LicenseIncluded` | `BasePrice`, `HybridFailoverRights` | Yes | [SQL Managed Instance license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-sql-db-managed-instance/sql-mi-license-type-compliance) |

The policy samples can overwrite additional source values, such as `DR` for SQL Server on Azure VMs. Review the selected sample before you deploy a policy assignment.
