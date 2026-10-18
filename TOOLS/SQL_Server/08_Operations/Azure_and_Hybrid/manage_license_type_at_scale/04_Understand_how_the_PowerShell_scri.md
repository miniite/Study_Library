---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/04_Understand_how_the_PowerShell_scri"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Understand how the PowerShell script works

[← Review supported resources and license values](<03_Review_supported_resources_and_lic.md>) · [Preview the pay-as-you-go transition →](<05_Preview_the_pay_as_you_go_transiti.md>) · section 4/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the PowerShell script to modify all resources within a resource group, all resources within a subscription, and all resources across one or more subscriptions within an entire tenant.

The script is self-contained and works across the supported SQL resources. When you set `-TargetLicenseType` to the default `PAYG`, it translates that value to the pay-as-you-go value required by each resource type, as shown in [Review supported resources and license values](#review-supported-resources-and-license-values). In a single run, it connects to the selected tenant once and reuses the session for subsequent resource operations. Subscription discovery is restricted to that tenant.

When the script reuses an existing Azure session, it prompts you to confirm the account and tenant. Review these details before continuing. For unattended runs, specify `-Force` to skip account confirmation and missing-module installation prompts. Without `-Force`, the script stops if it needs confirmation in a noninteractive session. This switch doesn't grant permissions or replace authentication.

The script retries transient Azure and authentication failures with increasing delays. If it can't resolve the selected subscriptions after retrying, it stops and reports the error instead of treating the scope as empty.

By default, the generated working folder remains after the script finishes. To remove it after a run, specify `-cleanDownloads $true`.

The script prints a summary by resource type and lists the cause for each failed or skipped resource. When the script finds matching resources, it also creates a `ModifiedResources_<timestamp>.csv` report with `UpdateResult` and `UpdateError` columns.

The following parameters control the script's scope and execution:

| Parameter | Accepted value or default | Purpose |
| --- | --- | --- |
| `-Target` | `Arc`, `Azure`, or `Both` (default) | Selects SQL Server enabled by Azure Arc resources, Azure SQL resources including SQL Server on Azure VMs, or both groups. |
| `-RunMode` | `Single` (default) or `Scheduled` | Runs the transition once or configures daily Azure Automation runbooks. |
| `-TargetLicenseType` | `PAYG` | Selects pay-as-you-go as the target license model for the procedures in this article. |
| `-targetSubscription` | Subscription ID; all accessible subscriptions in the tenant by default | Limits the transition to one subscription. |
| `-targetResourceGroup` | Resource group name; all resource groups by default | Limits the transition to one resource group. |
| `-TenantId` | Tenant ID; current Az PowerShell context by default | Selects the Microsoft Entra tenant. |
| `-ReportOnly` | Switch; disabled by default | Reports qualifying resources without changing them. |
| `-Force` | Switch; disabled by default | Skips missing-module installation and account/tenant confirmation prompts. Required for unattended runs that need these confirmations. |
| `-WaitForCompletion` | Switch; disabled by default | Waits for submitted changes to reach a terminal state when supported. |
| `-UsePcoreLicense` | `No` (default) or `Yes` | Controls physical-core licensing for SQL Server enabled by Azure Arc. |
| `-AutomationAccResourceGroupName` | Required with `-RunMode Scheduled` | Selects the resource group for the Automation account. |
| `-AutomationAccountName` | `aaccAzureArcSQLLicenseType` by default | Sets the Automation account name. |
| `-Location` | Required with `-RunMode Scheduled` | Selects the Azure region for the Automation account and resource group. |
| `-cleanDownloads` | `$false` (default) or `$true` | Removes the generated working folder after the script finishes. |

The default execution behavior depends on the resource type:

| Resource | Default behavior | With `-WaitForCompletion` |
| --- | --- | --- |
| Azure SQL Database, elastic pools, Azure SQL Managed Instance, and instance pools | Starts an asynchronous PowerShell job with `-AsJob` and reports `RequestSubmitted` | Waits and reports `Updated` |
| SQL Server enabled by Azure Arc | Submits an asynchronous extension update and reports `RequestSubmitted` | Polls the extension and reports `Succeeded`, `Failed`, or `TimedOut` |
| SQL Server on Azure Virtual Machines | Waits and reports `Updated` | Same behavior |
