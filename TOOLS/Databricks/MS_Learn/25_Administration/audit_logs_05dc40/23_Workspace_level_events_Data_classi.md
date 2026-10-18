---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/23_Workspace_level_events_Data_classi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Data classification events

[← Workspace-level events - Zerobus Ingest events](<22_Workspace_level_events_Zerobus_Ing.md>) · [Workspace-level events - Data monitoring events →](<24_Workspace_level_events_Data_monito.md>) · section 23/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [data classification](<../../27_Unity_Catalog/data_classification/_index.md>). Enabling, updating, or disabling data classification for a catalog is recorded here, including operations on [custom classifiers (Beta)](<../../27_Unity_Catalog/data_classification_custom_classifiers/_index.md>). The classification scans themselves run automatically against the metastore and do not generate per-scan audit events. For logs of sensitive data detections, see [Data classification system table reference](<../data_classification.md>).

These events are logged under the `service_name` of `dataClassification`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `CreateCatalogConfig` | A user enables data classification on a catalog. | - `catalog_config.auto_tag_configs.auto_tagging_mode` - `catalog_config.auto_tag_configs.classification_tag` - `catalog_config.auto_tag_configs.classification_tag_value` - `catalog_config.effective_auto_tag_configs.auto_tagging_mode` - `catalog_config.effective_auto_tag_configs.classification_tag` - `catalog_config.effective_auto_tag_configs.classification_tag_value` - `catalog_config.excluded_schemas.names` - `catalog_config.included_schemas.names` - `catalog_config.name` - `catalog_config.usage_policy_id` - `parent` |
| `CreateCustomClass` | A user creates a custom classifier. | - `custom_class.example_columns.column_name` - `custom_class.example_columns.table_full_name` - `custom_class.tag_key` - `custom_class.tag_value` |
| `DeleteCatalogConfig` | A user disables data classification on a catalog. | - `name` |
| `DeleteCustomClass` | A user deletes a custom classifier. | - `tag_key` - `tag_value` |
| `GetCatalogConfig` | A user views the data classification configuration for a catalog. | - `name` |
| `GetCustomClass` | A user views a custom classifier. | - `tag_key` - `tag_value` |
| `ListCustomClasses` | A user lists the custom classifiers in a metastore. |  |
| `UpdateCatalogConfig` | A user updates the data classification configuration for a catalog, such as auto-tagging mode, classification tags, or the included or excluded schemas. | - `catalog_config.auto_tag_configs.auto_tagging_mode` - `catalog_config.auto_tag_configs.classification_tag` - `catalog_config.auto_tag_configs.classification_tag_value` - `catalog_config.effective_auto_tag_configs.auto_tagging_mode` - `catalog_config.effective_auto_tag_configs.classification_tag` - `catalog_config.effective_auto_tag_configs.classification_tag_value` - `catalog_config.excluded_schemas.names` - `catalog_config.included_schemas.names` - `catalog_config.name` - `catalog_config.usage_policy_id` |
| `UpdateCustomClass` | A user updates a custom classifier. | - `custom_class.example_columns.column_name` - `custom_class.example_columns.table_full_name` - `custom_class.tag_key` - `custom_class.tag_value` - `tag_key` - `tag_value` |
