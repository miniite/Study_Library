---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/41_Workspace_level_events_Feature_sto"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Feature store events

[← Workspace-level events - Model serving events](<40_Workspace_level_events_Model_servi.md>) · [Workspace-level events - Unity Catalog HTTP connection events →](<42_Workspace_level_events_Unity_Catal.md>) · section 41/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 41/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to the [Databricks Feature Store](<../../15_Machine_learning/feature_store/_index.md>).

These events are logged under the `service_name` of `featureStore`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `addConsumer` | A consumer is added to the feature store. | - `features` - `job_run` - `notebook` |
| `addDataSources` | A data source is added to a feature table. | - `feature_table` - `paths` - `tables` |
| `addProducer` | A producer is added to a feature table. | - `feature_table` - `job_run` - `notebook` - `producer_action` |
| `batchCreateMaterializedFeatures` | Materialized features are created in a batch. | - `requests` |
| `changeFeatureTableAcl` | Permissions are changed in a feature table. | - `aclPermissionSet` - `resourceId` - `shardName` - `targetUserId` |
| `createFeatureSpec` | A feature specification is created. | - `feature_spec_yaml` - `name` |
| `createFeatureTable` | A feature table is created. | - `description` - `is_imported` - `name` - `partition_keys` - `primary_keys` - `timestamp_keys` |
| `createFeatureV2` | A feature is created. | - `feature` |
| `createFeatures` | Features are created in a feature table. | - `feature_table` - `features` |
| `deleteFeatureTable` | A feature table is deleted. | - `dry_run` - `name` |
| `deleteFeatureV2` | A feature is deleted. | - `full_name` |
| `deleteMaterializedFeature` | A materialized feature is deleted. | - `materialized_feature_id` |
| `deleteTags` | Tags are deleted from a feature table. | - `feature_table_id` - `keys` |
| `generateFeatureSpecYaml` | A feature specification YAML is generated. | - `exclude_columns` - `feature_spec_yaml` - `features` - `input_columns` |
| `getBrickstoreOnlineTableMetadata` | A user gets Brickstore online table metadata. | - `feature_table_features` |
| `getConsumers` | A user makes a call to get the consumers in a feature table. | - `feature_table` |
| `getFeatureStoreWidePermissions` | A user gets feature store-wide permissions. | none |
| `getFeatureTable` | A user makes a call to get feature tables. | - `exclude_online_stores` - `include_producers` - `name` |
| `getFeatureTablesById` | A user makes a call to get feature table IDs. | - `ids` |
| `getFeatureV2` | A user makes a call to get a feature. | - `full_name` |
| `getFeatures` | A user makes a call to get features. | - `feature_table` - `max_results` |
| `getMaterializedFeature` | A user makes a call to get a materialized feature. | - `materialized_feature_id` |
| `getModelServingMetadata` | A user makes a call to get Model Serving metadata. | - `feature_table_features` |
| `getOnlineFeatureTables` | A user gets online feature tables. | - `create_if_not_exist` - `feature_table_features` - `include_brickstore` - `is_v1_serving` |
| `getOnlineStore` | A user makes a call to get online store details. | - `cloud` - `feature_table` - `online_table` - `store_type` |
| `getOnlineStores` | A user gets online stores. | - `feature_tables` |
| `getTags` | A user makes a call to get tags for a feature table. | - `feature_table_id` |
| `listFeaturesV2` | A user makes a call to list features. | - `catalog_name` - `schema_name` |
| `listMaterializedFeatures` | A user makes a call to list materialized features. | - `feature_name` |
| `logFeatureStoreClientEvent` | A feature store client event is logged. | - `aggregate_features` - `create_materialized_view` |
| `publishFeatureTable` | A feature table is published. | - `cloud` - `feature_table` - `host` - `online_table` - `port` - `read_secret_prefix` - `store_type` - `write_secret_prefix` |
| `searchFeatureTables` | A user searches for feature tables. | - `catalog_names` - `exclude_online_stores` - `is_multi_catalog` - `max_results` - `owner_ids` - `page_token` - `search_scopes` - `sort_order` - `text` |
| `setTags` | Tags are added to a feature table. | - `feature_table_id` - `tags` |
| `systemGetMaterializedFeature` | The system makes a call to get a materialized feature on behalf of a user. | - `materialized_feature_id` |
| `systemUpdateMaterializedFeature` | A materialized feature is updated by the system on behalf of a user. | - `materialized_feature_id` |
| `updateFeatureTable` | A feature table is updated. | - `description` - `name` |
