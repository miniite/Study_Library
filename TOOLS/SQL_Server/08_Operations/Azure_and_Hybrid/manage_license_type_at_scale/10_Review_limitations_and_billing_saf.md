---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/manage_license_type_at_scale/10_Review_limitations_and_billing_saf"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate the transition to pay-as-you-go SQL licensing at scale - Review limitations and billing safeguards

[← Validate the pay-as-you-go transition](<09_Validate_the_pay_as_you_go_transit.md>) · [Troubleshoot automation failures →](<11_Troubleshoot_automation_failures.md>) · section 10/12 of [Automate the transition to pay-as-you-go SQL licensing at scale](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Learn how to preview, automate, and enforce transitions to pay-as-you-go SQL licensing at scale across Azure SQL and SQL Server enabled by Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale](https://learn.microsoft.com/en-us/sql/sql-server/manage-license-type-at-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- SQL Server on Azure VMs must be running. The script skips stopped or deallocated VMs and doesn't start them.
- The script excludes SQL Server on Azure VMs that use the `DR` license type, so it doesn't overwrite the license setting for a passive HA/DR replica.
- The script doesn't expose the recurring billing consent option of its embedded Arc handler. For CSP-managed Arc resources that require recurring billing consent, use the [Arc-enabled SQL Server license type compliance](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/azure-arc-enabled-sql-server/compliance/arc-sql-license-type-compliance) policy, which configures consent when it applies `PAYG`.
- A default asynchronous run favors scale over immediate confirmation. Use `-WaitForCompletion` when you need the script to observe terminal results before it exits.
- SQL Server on Azure VM updates always wait for the operation to finish, regardless of whether you specify `-WaitForCompletion`.
