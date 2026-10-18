---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/02_Choose_an_automation_method"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Choose an automation method

[← Prerequisites](<01_Prerequisites.md>) · [Review supported resources and license values →](<03_Review_supported_resources_and_lic.md>) · section 2/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose between:

- PowerShell for cross-resource transitions to pay-as-you-go licensing.
- Azure Policy for continuous pay-as-you-go enforcement for one resource type.

The following table provides details about each automation method:

| Scenario | Recommended method |
| --- | --- |
| Review or apply pay-as-you-go changes across multiple SQL resource types | [`manage-payg-transition.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1) |
| Transition all supported resources in a subscription or tenant to pay-as-you-go licensing | [`manage-payg-transition.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1) |
| Run a pay-as-you-go transition on a recurring schedule | [`manage-payg-transition.ps1`](https://github.com/microsoft/sql-server-samples/blob/master/samples/manage/manage-payg-transition/manage-payg-transition.ps1) in scheduled mode |
| Continuously enforce pay-as-you-go licensing for one resource type and remediate drift | A resource-specific Azure Policy sample |
| Change one resource manually | The product-specific licensing article |
