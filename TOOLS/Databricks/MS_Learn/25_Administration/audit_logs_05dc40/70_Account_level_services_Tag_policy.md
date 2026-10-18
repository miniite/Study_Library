---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/70_Account_level_services_Tag_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Tag policy events

[← Account-level services - Serverless usage policy events](<69_Account_level_services_Serverless.md>) · [Account-level services - Managed disaster recovery events →](<71_Account_level_services_Managed_dis.md>) · section 70/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 70/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level and are related to [governed tags](<../../27_Unity_Catalog/governed_tags/_index.md>).

These events are logged under the `service_name` of `tagging`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createTagPolicy` | A tag policy is created. | - `tag_policy` |
| `deleteTagPolicy` | A tag policy is deleted. | - `tag_key` |
| `getTagPolicy` | A user requests details of a tag policy. | - `tag_key` |
| `listTagPolicies` | A user requests a list of tag policies. |  |
| `updateTagPolicy` | A tag policy is updated. | - `tag_policy` |
