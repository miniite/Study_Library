---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/06_Run_a_one_time_pay_as_you_go_trans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Run a one-time pay-as-you-go transition with PowerShell

[← Preview the pay-as-you-go transition](<05_Preview_the_pay_as_you_go_transiti.md>) · [Schedule recurring pay-as-you-go transitions with PowerShell →](<07_Schedule_recurring_pay_as_you_go_t.md>) · section 6/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run the pay-as-you-go transition only after you confirm the target scope and approve every resource in the preview report.

1. Remove `-ReportOnly`, and add `-WaitForCompletion` to wait for confirmed outcomes where the resource provider supports them:

   ```powershell
   .\manage-payg-transition.ps1 `
       -Target Both `
       -TenantId "<tenant-id>" `
       -targetSubscription "<subscription-id>" `
       -TargetLicenseType PAYG `
       -WaitForCompletion
   ```

1. Review the generated CSV report. Investigate every `Failed` or `TimedOut` result, and confirm the resource state for every submitted change.

The `PAYG` value sets pay-as-you-go as the target license model.

If you omit `-WaitForCompletion`, asynchronous changes have an `UpdateResult` of `RequestSubmitted`. This result doesn't confirm that the license type finished changing. SQL Server on Azure VM updates always wait and report `Updated` after a successful update.
