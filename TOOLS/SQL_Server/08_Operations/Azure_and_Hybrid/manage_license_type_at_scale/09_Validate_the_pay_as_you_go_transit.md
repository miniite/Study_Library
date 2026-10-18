---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/09_Validate_the_pay_as_you_go_transit"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Validate the pay-as-you-go transition

[← Enforce pay-as-you-go licensing with Azure Policy](<08_Enforce_pay_as_you_go_licensing_wi.md>) · [Review limitations and billing safeguards →](<10_Review_limitations_and_billing_saf.md>) · section 9/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The CSV report includes an `UpdateResult` and an `UpdateError` for each selected resource. Interpret common results as follows:

| Result | Meaning | Next action |
| --- | --- | --- |
| `ReportOnly` | The script identified a qualifying resource in read-only mode and didn't submit a change. | Confirm that the resource should use pay-as-you-go licensing before you run the transition. |
| `RequestSubmitted` | Azure accepted an asynchronous request. | Wait for the resource operation to finish, and then validate the resource state. |
| `Updated` or `Succeeded` | The script observed a successful terminal result. | Confirm the license type on the resource. |
| `Failed` | The service rejected the update or returned a failed terminal state. | Review `UpdateError`, correct the problem, and rerun the preview. |
| `TimedOut` | The Arc extension didn't reach a terminal state before the polling limit. | Check the extension state. The update might complete after the script stops waiting. |
| `SkippedNotRunning` | The SQL Server VM isn't running, so the script didn't update it. | Start the VM when appropriate, and rerun the transition. |

To confirm the current license type and provisioning state for SQL Server enabled by Azure Arc, run the following Azure Resource Graph query:

```powershell
Search-AzGraph -Query @"
resources
| where type =~ 'microsoft.hybridcompute/machines/extensions'
| where properties.type in~ ('WindowsAgent.SqlServer', 'LinuxAgent.SqlServer')
| project name = split(id, '/')[8],
          licenseType = properties.settings.LicenseType,
          state = properties.provisioningState
"@
```

After submitted operations finish, rerun the same scope with `-ReportOnly`:

```powershell
.\manage-payg-transition.ps1 `
    -Target Both `
    -TenantId "<tenant-id>" `
    -targetSubscription "<subscription-id>" `
    -TargetLicenseType PAYG `
    -ReportOnly
```

The script excludes resources that already use pay-as-you-go licensing. A fully converged scope reports no resources to update. Investigate any resource that still appears before you consider the transition complete.
