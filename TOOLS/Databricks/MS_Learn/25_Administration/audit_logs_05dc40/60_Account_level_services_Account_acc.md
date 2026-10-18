---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/60_Account_level_services_Account_acc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Account access control events

[← Workspace-level events - Databricks workspace access events](<59_Workspace_level_events_Databricks.md>) · [Account-level services - Federation policy events →](<61_Account_level_services_Federation.md>) · section 60/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 60/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the account level and are related to the [Account Access Control API (Public Preview)](https://docs.databricks.com/api/account/accountaccesscontrol).

These events are logged under the `service_name` of `accountsAccessControl`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `updateRuleSet` | A user updates a rule set using the Account Access Control API. | - `account_id` - `name`: Name of the rule set - `rule_set` - `authz_identity` |
