---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/11_Troubleshoot_automation_failures"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Troubleshoot automation failures

[← Review limitations and billing safeguards](<10_Review_limitations_and_billing_saf.md>) · [Permissions by resource type →](<12_Permissions_by_resource_type.md>) · section 11/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the generated report and Azure operation status to identify resources that weren't updated.

- If the report is empty, confirm the tenant, subscription, and resource group. An empty report is expected when all in-scope resources already use pay-as-you-go licensing.
- If an Arc-enabled resource is skipped, restore connectivity for the Azure Connected Machine agent, confirm that the provisioning state for the Azure extension for SQL Server is `Succeeded`, and then rerun the preview.
- If `UpdateResult` is `RequestSubmitted`, don't treat the request as complete. Check the resource state or rerun the preview after the Azure operation finishes.
- If an Azure SQL or SQL Server on Azure VM operation fails, review the reported error, confirm that the required Az PowerShell modules are available, and verify that your account is authorized for the target subscription.
- If an unattended run stops at an installation or account confirmation, verify the tenant and account, then rerun with `-Force` after approving those actions.
- If scheduled mode fails, confirm that the Automation account managed identity has the roles listed in the source sample.
- If policy remediation returns `PolicyAuthorizationFailed`, confirm that the assignment identity has the product-specific role, **Reader**, and **Resource Policy Contributor** at the assignment scope. Rerun the deployment script, or rerun the remediation script with `-GrantMissingPermissions` after the signed-in identity can create role assignments.

For the complete source, see [`manage-payg-transition.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1).
