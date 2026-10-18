---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/07_Schedule_recurring_pay_as_you_go_t"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Schedule recurring pay-as-you-go transitions with PowerShell

[← Run a one-time pay-as-you-go transition with PowerShell](<06_Run_a_one_time_pay_as_you_go_trans.md>) · [Enforce pay-as-you-go licensing with Azure Policy →](<08_Enforce_pay_as_you_go_licensing_wi.md>) · section 7/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scheduled mode creates or updates one Azure Automation runbook for each selected target, links each runbook to a daily schedule, and starts a one-time job immediately. Provide an Automation account resource group and Azure region. The default Automation account name is `aaccAzureArcSQLLicenseType`. Scheduled mode uses the Automation account's managed identity.

1. Schedule the transition for Azure SQL and SQL Server enabled by Azure Arc resources in one subscription:

   ```powershell
   .\manage-payg-transition.ps1 `
       -Target Both `
       -RunMode Scheduled `
       -TenantId "<tenant-id>" `
       -targetSubscription "<subscription-id>" `
       -TargetLicenseType PAYG `
       -AutomationAccResourceGroupName "<automation-resource-group>" `
       -AutomationAccountName "<automation-account>" `
       -Location "<azure-region>"
   ```

1. In the Automation account, confirm that the runbooks are published, linked to a daily schedule, and able to start a job with the selected parameters.

If the Azure target includes SQL Managed Instance pools, assign the Automation account's managed identity **Contributor** or a custom role with `Microsoft.Sql/instancePools/read` and `Microsoft.Sql/instancePools/write`. The scheduled setup doesn't assign a built-in role that grants these permissions.
