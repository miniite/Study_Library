---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/61_Account_level_services_Federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Federation policy events

[← Account-level services - Account access control events](<60_Account_level_services_Account_acc.md>) · [Account-level services - Account-level authentication events →](<62_Account_level_services_Account_lev.md>) · section 61/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 61/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level and are related to federation policies.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createFederationPolicy` | An account admin creates an account or service principal federation policy. | - `policy_id` - `service_principal_id` (optional) |
| `deleteFederationPolicy` | An account admin deletes an account or service principal federation policy. | - `policy_id` - `service_principal_id` (optional) |
| `updateFederationPolicy` | An account admin updates an account or service principal federation policy. | - `policy_id` - `service_principal_id` (optional) |

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the account level. This service includes events related to account-level management.
