---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale

**Learn page, split into 12 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server on Azure Virtual Machines](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to:

- Review and transition multiple SQL products to pay-as-you-go licensing with a single PowerShell script.
- Continuously enforce pay-as-you-go licensing for one resource type with Azure Policy.

The automation in this article applies to [SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview), [SQL Server on Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview), [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview), and [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview).

Changing a licensing agreement doesn't change the license type configured for your SQL resources. The workflows in this article help you transition resources to pay-as-you-go billing after SQL licenses with Software Assurance, SQL subscription licenses, or Service Provider License Agreement (SPLA) licensing no longer apply.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Choose an automation method](<02_Choose_an_automation_method.md>)
3. [Review supported resources and license values](<03_Review_supported_resources_and_lic.md>)
4. [Understand how the PowerShell script works](<04_Understand_how_the_PowerShell_scri.md>)
5. [Preview the pay-as-you-go transition](<05_Preview_the_pay_as_you_go_transiti.md>)
6. [Run a one-time pay-as-you-go transition with PowerShell](<06_Run_a_one_time_pay_as_you_go_trans.md>)
7. [Schedule recurring pay-as-you-go transitions with PowerShell](<07_Schedule_recurring_pay_as_you_go_t.md>)
8. [Enforce pay-as-you-go licensing with Azure Policy](<08_Enforce_pay_as_you_go_licensing_wi.md>)
9. [Validate the pay-as-you-go transition](<09_Validate_the_pay_as_you_go_transit.md>)
10. [Review limitations and billing safeguards](<10_Review_limitations_and_billing_saf.md>)
11. [Troubleshoot automation failures](<11_Troubleshoot_automation_failures.md>)
12. [Permissions by resource type](<12_Permissions_by_resource_type.md>)
