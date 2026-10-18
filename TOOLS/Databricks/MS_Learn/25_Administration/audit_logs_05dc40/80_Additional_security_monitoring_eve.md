---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/80_Additional_security_monitoring_eve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Additional security monitoring events - SQL table access events

[← Additional security monitoring events - Antivirus monitoring events](<79_Additional_security_monitoring_eve.md>) · [Deprecated log events →](<81_Deprecated_log_events.md>) · section 80/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 80/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The `sqlPermissions` service includes events related to the legacy Hive metastore table access control. Databricks recommends that you [upgrade the tables managed by the Hive metastore to the Unity Catalog metastore](<../../27_Unity_Catalog/migrate/_index.md>).

These events are logged at the workspace level.

These events are logged under the `service_name` of `sqlPermissions`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `changeSecurableOwner` | Workspace admin or owner of an object transfers object ownership. | - `securable` - `principal` |
| `createSecurable` | User creates a securable object. | - `securable` |
| `denyPermission` | Object owner denies privileges on a securable object. | - `permission` |
| `grantPermission` | Object owner grants permission on a securable object. | - `permission` |
| `removeAllPermissions` | User drops a securable object. | - `securable` |
| `renameSecurable` | User renames a securable object. | - `before` - `after` |
| `requestPermissions` | User requests permissions on a securable object. | - `requests` - `denied` - `permitted` |
| `revokePermission` | Object owner revokes permissions on their securable object. | - `permission` |
| `showPermissions` | User views securable object permissions. | - `securable` - `principal` |
