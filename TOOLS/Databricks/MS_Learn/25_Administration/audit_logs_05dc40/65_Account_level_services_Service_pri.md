---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/65_Account_level_services_Service_pri"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Service principal credentials events

[← Account-level services - Account-level token and settings events](<64_Account_level_services_Account_lev.md>) · [Account-level services - Account provisioning events →](<66_Account_level_services_Account_pro.md>) · section 65/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 65/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level. These events are related to [service credentials](<../../06_Data_guides/manage_service_credentials.md>).

These events are logged under the `service_name` of `servicePrincipalCredentials`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `create` | Account admin generates an OAuth secret for the service principal. | - `account_id` - `service_principal` - `secret_id` - `lifetime` |
| `list` | Account admin lists all OAuth secrets under a service principal. | - `account_id` - `service_principal` |
| `delete` | Account admin deletes a service principal's OAuth secret. | - `account_id` - `service_principal` - `secret_id` |
