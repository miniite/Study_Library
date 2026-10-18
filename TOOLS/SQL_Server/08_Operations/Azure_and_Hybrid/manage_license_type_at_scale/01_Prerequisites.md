---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Prerequisites

[← overview](<_index.md>) · [Choose an automation method →](<02_Choose_an_automation_method.md>) · section 1/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An Azure account with access to the tenant and subscriptions that contain the SQL resources.
- PowerShell 5 or later with the [Az PowerShell module](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell).
- The **Contributor** role in each subscription that you modify. For least-privilege alternatives, review [Permissions by resource type](#permissions-by-resource-type).
- For scheduled mode, permission to create role assignments at the target subscription scope, or the required roles preassigned to the Automation account's managed identity.
- The authority to change billing settings and attest to the licensing terms for the target resources.

The script uses `Az.Accounts`, `Az.Sql`, `Az.SqlVirtualMachine`, `Az.ConnectedMachine`, and `Az.ResourceGraph`. When a required module is missing, the script prompts before installing it from the PowerShell Gallery for the current user.

You can run the script in the PowerShell environment in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview). Specify `-TenantId` when your account can access more than one tenant.
