---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/05_Preview_the_pay_as_you_go_transiti"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Preview the pay-as-you-go transition

[← Understand how the PowerShell script works](<04_Understand_how_the_PowerShell_scri.md>) · [Run a one-time pay-as-you-go transition with PowerShell →](<06_Run_a_one_time_pay_as_you_go_trans.md>) · section 5/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [`manage-payg-transition.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1) script provides one entry point for Azure SQL and SQL Server enabled by Azure Arc resources.

With the PowerShell script, you can specify a single subscription to scan. If you don't specify a subscription, the script scans all subscriptions your role can access.

1. Download the script.

   ```powershell
   $scriptUri = "https://raw.githubusercontent.com/microsoft/sql-server-samples/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1"
   Invoke-WebRequest -Uri $scriptUri -OutFile ".\manage-payg-transition.ps1"
   ```

1. Sign in to the tenant that contains the resources.

   ```powershell
    Connect-AzAccount -TenantId "<tenant-id>"
   ```

1. Run a read-only preview for a single subscription. Specify `-TenantId` even when you already have an Azure context so that the script doesn't use the wrong tenant:

   ```powershell
   .\manage-payg-transition.ps1 `
       -Target Both `
       -TenantId "<tenant-id>" `
       -targetSubscription "<subscription-id>" `
       -TargetLicenseType PAYG `
       -ReportOnly
   ```

1. If the script finds matching resources, open the newest `ModifiedResources_<timestamp>.csv` report. Confirm that every listed resource should change:

   ```powershell
   $report = Get-ChildItem -Filter "ModifiedResources_*.csv" |
       Sort-Object LastWriteTime -Descending |
       Select-Object -First 1

   Import-Csv $report.FullName | Format-Table
   ```

Resources that already use pay-as-you-go licensing don't appear in the report. If the script finds no matching resources, it doesn't create a CSV file. To reduce the scope, specify `-targetResourceGroup`. Set `-Target` to `Azure` to process Azure SQL resources, including SQL Server on Azure VMs. Set it to `Arc` to process only SQL Server enabled by Azure Arc resources.
