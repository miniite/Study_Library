---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/73_Account_level_services_Unity_Catal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Unity Catalog events

[← Account-level services - Pages events](<72_Account_level_services_Pages_event.md>) · [Account-level services - Lineage tracking events →](<74_Account_level_services_Lineage_tra.md>) · section 73/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 73/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

The following diagnostic events are related to Unity Catalog. OpenSharing events are also logged under the `unityCatalog` service. For OpenSharing events, see [OpenSharing events](#ds). Unity Catalog events are logged at the account level, so `workspace_id` is recorded as `0`. The originating workspace ID is included in `request_params.workspace_id`.

These events are logged under the `service_name` of `unityCatalog`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createMetastore` | Account admin creates a metastore. | - `name` - `storage_root` - `workspace_id` - `metastore_id` |
| `getMetastore` | Account admin requests metastore ID. | - `id` - `workspace_id` - `metastore_id` |
| `getMetastoreSummary` | Account admin requests details about a metastore. | - `workspace_id` - `metastore_id` |
| `listMetastores` | Account admin requests a list of all metastores in an account. | - `workspace_id` |
| `updateMetastore` | Account admin makes an update to a metastore. | - `id` - `owner` - `workspace_id` - `metastore_id` |
| `deleteMetastore` | Account admin deletes a metastore. | - `id` - `force` - `workspace_id` - `metastore_id` |
| `updateMetastoreAssignment` | Account admin makes an update to a metastore's workspace assignment. | - `workspace_id` - `metastore_id` - `default_catalog_name` |
| `createExternalLocation` | Account admin creates an external location. | - `name` - `skip_validation` - `url` - `credential_name` - `workspace_id` - `metastore_id` |
| `getExternalLocation` | Account admin requests details about an external location. | - `name_arg` - `include_browse` - `workspace_id` - `metastore_id` |
| `listExternalLocations` | Account admin request list of all external locations in an account. | - `url` - `max_results` - `workspace_id` - `metastore_id` |
| `updateExternalLocation` | Account admin makes an update to an external location. | - `name_arg` - `owner` - `workspace_id` - `metastore_id` |
| `deleteExternalLocation` | Account admin deletes an external location. | - `name_arg` - `force` - `workspace_id` - `metastore_id` |
| `createCatalog` | User creates a catalog. | - `name` - `comment` - `workspace_id` - `metastore_id` |
| `deleteCatalog` | User deletes a catalog. | - `name_arg` - `workspace_id` - `metastore_id` |
| `getCatalog` | User requests details about a catalog. | - `name_arg` - `dependent` - `workspace_id` - `metastore_id` |
| `updateCatalog` | User updates a catalog. | - `name_arg` - `isolation_mode` - `comment` - `workspace_id` - `metastore_id` |
| `listCatalogs` | User makes a call to list all catalogs in the metastore. | - `name_arg` - `workspace_id` - `metastore_id` |
| `createSchema` | User creates a schema. | - `name` - `catalog_name` - `comment` - `workspace_id` - `metastore_id` |
| `deleteSchema` | User deletes a schema. | - `full_name_arg` - `force` - `workspace_id` - `metastore_id` |
| `getSchema` | User requests details about a schema. | - `full_name_arg` - `dependent` - `workspace_id` - `metastore_id` |
| `listSchemas` | User requests a list of all schemas in a catalog. | - `catalog_name` |
| `updateSchema` | User updates a schema. | - `full_name_arg` - `name` - `workspace_id` - `metastore_id` - `comment` |
| `createStagingTable` |  | - `name` - `catalog_name` - `schema_name` - `workspace_id` - `metastore_id` |
| `createTable` | User creates a table. The request parameters differ depending on the type of table created. | - `name` - `data_source_format` - `catalog_name` - `schema_name` - `storage_location` - `columns` - `dry_run` - `table_type` - `view_dependencies` - `view_definition` - `sql_path` - `comment` |
| `deleteTable` | User deletes a table. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `getTable` | User requests details about a table. | - `include_delta_metadata` - `full_name_arg` - `dependent` - `workspace_id` - `metastore_id` |
| `privilegedGetTable` |  | - `full_name_arg` |
| `listTables` | User makes a call to list all tables in a schema. | - `catalog_name` - `schema_name` - `workspace_id` - `metastore_id` - `include_browse` |
| `listTableSummaries` | User gets an array of summaries for tables for a schema and catalog within the metastore. | - `catalog_name` - `schema_name_pattern` - `workspace_id` - `metastore_id` |
| `updateTables` | User makes an update to a table. The request parameters displayed vary depending on the type of table updates made. | - `full_name_arg` - `table_type` - `table_constraint_list` - `data_source_format` - `columns` - `dependent` - `row_filter` - `storage_location` - `sql_path` - `view_definition` - `view_dependencies` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `createStorageCredential` | Account admin creates a storage credential. You might see an additional request parameter based on your cloud provider credentials. | - `name` - `comment` - `workspace_id` - `metastore_id` |
| `listStorageCredentials` | Account admin makes a call to list all storage credentials in the account. | - `workspace_id` - `metastore_id` |
| `getStorageCredential` | Account admin requests details about a storage credential. | - `name_arg` - `workspace_id` - `metastore_id` |
| `updateStorageCredential` | Account admin makes an update to a storage credential. | - `name_arg` - `owner` - `workspace_id` - `metastore_id` |
| `deleteStorageCredential` | Account admin deletes a storage credential. | - `name_arg` - `workspace_id` - `metastore_id` |
| `generateTemporaryTableCredential` | Logged whenever a temporary credential is granted for a table. You can use this event to determine who queried what and when. | - `credential_id` - `credential_type` - `credential_kind` - `is_permissions_enforcing_client` - `table_full_name` - `operation` - `table_id` - `workspace_id` - `table_url` - `metastore_id` |
| `generateTemporaryPathCredential` | Logged whenever a temporary credential is granted for a path. | - `url` - `operation` - `make_path_only_parent` - `credential_kind` - `fallback_enabled` - `workspace_id` - `metastore_id` |
| `checkPathAccess` | Logged whenever user permissions are checked for a given path. | - `path` - `fallback_enabled` |
| `getPermissions` | User makes a call to get permission details for a securable object. This call doesn't return inherited permissions, only explicitly assigned permissions. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` |
| `getEffectivePermissions` | User makes a call to get all permission details for a securable object. An effective permissions call returns both explicitly assigned and inherited permissions. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` |
| `updatePermissions` | User updates permissions on a securable object. | - `securable_type` - `changes` - `securable_full_name` - `workspace_id` - `metastore_id` |
| `metadataSnapshot` | User queries the metadata from a previous table version. | - `securables` - `include_delta_metadata` - `workspace_id` - `metastore_id` |
| `metadataAndPermissionsSnapshot` | User queries the metadata and permissions from a previous table version. | - `securables` - `include_delta_metadata` - `workspace_id` - `metastore_id` |
| `updateMetadataSnapshot` | User updates the metadata from a previous table version. | - `table_list_snapshots` - `schema_list_snapshots` - `workspace_id` - `metastore_id` |
| `getForeignCredentials` | User makes a call to get details about a foreign table. | - `securables` - `workspace_id` - `metastore_id` |
| `getInformationSchema` | User makes a call to get details about a schema. | - `table_name` - `page_token` - `required_column_names` - `row_set_type` - `required_column_names` - `workspace_id` - `metastore_id` |
| `createConstraint` | User creates a constraint for a table. | - `full_name_arg` - `constraint` - `workspace_id` - `metastore_id` |
| `deleteConstraint` | User deletes a constraint for a table. | - `full_name_arg` - `constraint` - `workspace_id` - `metastore_id` |
| `createPipeline` | User creates a Unity Catalog pipeline. | - `target_catalog_name` - `has_workspace_definition` - `id` - `workspace_id` - `metastore_id` |
| `updatePipeline` | User updates a Unity Catalog pipeline. | - `id_arg` - `definition_json` - `id` - `workspace_id` - `metastore_id` |
| `getPipeline` | User requests details about a Unity Catalog pipeline. | - `id` - `workspace_id` - `metastore_id` |
| `deletePipeline` | User deletes a Unity Catalog pipeline. | - `id` - `workspace_id` - `metastore_id` |
| `deleteResourceFailure` | Resource fails to delete. | none |
| `createVolume` | User creates a Unity Catalog volume. | - `name` - `catalog_name` - `schema_name` - `volume_type` - `storage_location` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `getVolume` | User makes a call to get information on a Unity Catalog volume. | - `volume_full_name` - `workspace_id` - `metastore_id` |
| `updateVolume` | User updates a Unity Catalog volume's metadata with the `ALTER VOLUME` or `COMMENT ON` calls. | - `volume_full_name` - `name` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `deleteVolume` | User deletes a Unity Catalog volume. | - `volume_full_name` - `workspace_id` - `metastore_id` |
| `listVolumes` | User makes a call to get a list of all Unity Catalog volumes in a schema. | - `catalog_name` - `schema_name` - `workspace_id` - `metastore_id` |
| `generateTemporaryVolumeCredential` | A temporary credential is granted for a volume. | - `volume_id` - `volume_full_name` - `operation` - `volume_storage_location` - `credential_id` - `credential_type` - `credential_kind` - `workspace_id` - `metastore_id` |
| `getTagSecurableAssignments` | Tag assignments for a securable are fetched. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` |
| `getTagSubentityAssignments` | Tag assignments for a subentity are fetched. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` - `subentity_name` |
| `UpdateTagSecurableAssignments` | Tag assignments for a securable are updated. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` - `changes` |
| `UpdateTagSubentityAssignments` | Tag assignments for a subentity are updated. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` - `subentity_name` - `changes` |
| `createRegisteredModel` | User creates a Unity Catalog registered model. | - `name` - `catalog_name` - `schema_name` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `getRegisteredModel` | User makes a call to get information on a Unity Catalog registered model. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `updateRegisteredModel` | User updates a Unity Catalog registered model's metadata. | - `full_name_arg` - `name` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `deleteRegisteredModel` | User deletes a Unity Catalog registered model. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `listRegisteredModels` | User makes a call to get a list of Unity Catalog registered models in a schema, or list models across catalogs and schemas. | - `catalog_name` - `schema_name` - `max_results` - `page_token` - `workspace_id` - `metastore_id` |
| `createModelVersion` | User creates a model version in Unity Catalog. | - `catalog_name` - `schema_name` - `model_name` - `source` - `comment` - `workspace_id` - `metastore_id` |
| `finalizeModelVersion` | User makes a call to "finalize" a Unity Catalog model version after uploading model version files to its storage location, making it read-only and usable in inference workflows. | - `full_name_arg` - `version_arg` - `workspace_id` - `metastore_id` |
| `getModelVersion` | User makes a call to get details on a model version. | - `full_name_arg` - `version_arg` - `workspace_id` - `metastore_id` |
| `getModelVersionByAlias` | User makes a call to get details on a model version using the alias. | - `full_name_arg` - `include_aliases` - `alias_arg` - `workspace_id` - `metastore_id` |
| `updateModelVersion` | User updates a model version's metadata. | - `full_name_arg` - `version_arg` - `name` - `owner` - `comment` - `workspace_id` - `metastore_id` |
| `deleteModelVersion` | User deletes a model version. | - `full_name_arg` - `version_arg` - `workspace_id` - `metastore_id` |
| `listModelVersions` | User makes a call to get a list of Unity Catalog model versions in a registered model. | - `catalog_name` - `schema_name` - `model_name` - `max_results` - `page_token` - `workspace_id` - `metastore_id` |
| `generateTemporaryModelVersionCredential` | A temporary credential is generated when a user performs a write (during initial model version creaiton) or read (after the model version has been finalized) on a model version. You can use this event to determine who accessed a model version and when. | - `full_name_arg` - `version_arg` - `operation` - `model_version_url` - `credential_id` - `credential_type` - `credential_kind` - `workspace_id` - `metastore_id` |
| `setRegisteredModelAlias` | User sets an alias on a Unity Catalog registered model. | - `full_name_arg` - `alias_arg` - `version` |
| `deleteRegisteredModelAlias` | User deletes an alias on a Unity Catalog registered model. | - `full_name_arg` - `alias_arg` |
| `getModelVersionByAlias` | User gets a Unity Catalog model version by alias. | - `full_name_arg` - `alias_arg` |
| `createConnection` | A new foreign connection is created. | - `name` - `connection_type` - `workspace_id` - `metastore_id` |
| `deleteConnection` | A foreign connection is deleted. | - `name_arg` - `workspace_id` - `metastore_id` |
| `getConnection` | A foreign connection is retrieved. | - `name_arg` - `workspace_id` - `metastore_id` |
| `updateConnection` | A foreign connection is updated. | - `name_arg` - `owner` - `workspace_id` - `metastore_id` |
| `listConnections` | Foreign connections in a metastore are listed. | - `workspace_id` - `metastore_id` |
| `createFunction` | User creates a new function. | - `function_info` - `workspace_id` - `metastore_id` |
| `updateFunction` | User updates a function. | - `full_name_arg` - `owner` - `workspace_id` - `metastore_id` |
| `listFunctions` | User requests a list of all functions within a specific parent catalog or schema. | - `catalog_name` - `schema_name` - `include_browse` - `workspace_id` - `metastore_id` |
| `getFunction` | User requests a function from a parent catalog or schema. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `deleteFunction` | User requests a function from a parent catalog or schema. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `generateTemporaryServiceCredential` | A temporary credential is generated to access a cloud service account from Databricks. | - `credential_id` - `credential_type` - `credential_kind` - `workspace_id` - `metastore_id` |
| `UpdateWorkspaceBindings` | A metastore admin or object owner updates the workspace bindings of a catalog, external location, or storage credential. | - `securable_type` - `securable_full_name` - `add`: Only logged when binding is assigned. Includes a list of workspace IDs and the binding type. - `remove`: Only logged when a binding is unassigned. Includes workspace IDs of affected workspaces. - `workspace_id` - `metastore_id` |
| `CreateSecurableTagAssignment` | A tag assignment is created on a securable. | - `securable_type` - `tag_value` - `securable_full_name` - `workspace_id` - `tag_key` - `metastore_id` |
| `CreateSubsecurableTagAssignment` | A tag assignment is created on a subsecurable. | - `securable_type` - `tag_value` - `subsecurable_name` - `securable_full_name` - `subsecurable_type` - `workspace_id` - `tag_key` - `metastore_id` |
| `DeleteSecurableTagAssignment` | A tag assignment on a securable is deleted. | - `securable_type` - `securable_full_name` - `workspace_id` - `tag_key` - `metastore_id` |
| `DeleteSubsecurableTagAssignment` | A tag assignment on a subsecurable is deleted. | - `securable_type` - `subsecurable_name` - `securable_full_name` - `subsecurable_type` - `workspace_id` - `tag_key` - `metastore_id` |
| `ListSecurableTagAssignments` | A user requests a list of tag assignments on a securable. | - `securable_type` - `securable_full_name` - `workspace_id` - `metastore_id` |
| `ListSubsecurableTagAssignments` | A user requests a list of tag assignments on a subsecurable. | - `securable_type` - `subsecurable_name` - `securable_full_name` - `subsecurable_type` - `workspace_id` - `metastore_id` |
| `createEntityTagAssignment` | A tag assignment is created on a Unity Catalog entity. | - `entity_name` - `entity_type` - `tag_key` - `tag_value` - `workspace_id` - `metastore_id` |
| `getEntityTagAssignment` | A user requests details of a tag assignment on a Unity Catalog entity. | - `entity_name` - `entity_type` - `tag_key` - `include_inherited` - `workspace_id` - `metastore_id` |
| `listEntityTagAssignments` | A user requests a list of tag assignments on a Unity Catalog entity. | - `entity_name` - `entity_type` - `max_results` - `include_inherited` - `workspace_id` - `metastore_id` |
| `updateEntityTagAssignment` | A tag assignment on a Unity Catalog entity is updated. | - `entity_name` - `entity_type` - `tag_key` - `tag_value` - `workspace_id` - `metastore_id` |
| `deleteEntityTagAssignment` | A tag assignment on a Unity Catalog entity is deleted. | - `entity_name` - `entity_type` - `tag_key` - `workspace_id` - `metastore_id` |
| `listSecurableTags` | A user requests a list of tags on a securable. | - `workspace_id` - `metastore_id` |
| `createPolicy` | ABAC policy is created. | - `policy_info` - `workspace_id` - `metastore_id` |
| `deletePolicy` | ABAC policy is deleted. | - `name` - `on_securable_type` - `on_securable_fullname` - `workspace_id` - `metastore_id` |
| `getPolicy` | User requests details about an ABAC policy. | - `name` - `on_securable_type` - `on_securable_fullname` - `workspace_id` - `metastore_id` |
| `listPolicies` | User requests a list of ABAC policies. | - `include_inherited` - `on_securable_type` - `on_securable_fullname` - `max_results` - `workspace_id` - `metastore_id` |
| `updatePolicy` | ABAC policy is updated. | - `name` - `policy_info` - `on_securable_type` - `on_securable_fullname` - `workspace_id` - `metastore_id` |
| `GetWorkspaceBindings` | User requests workspace binding details for a securable object. | - `securable_type` - `securable_full_name` - `max_results` - `workspace_id` - `metastore_id` |
| `UpdateCatalogWorkspaceBindings` | User updates workspace bindings for a catalog. | - `catalog_name` - `assign_workspaces` - `workspace_id` - `metastore_id` |
| `createCredential` | User creates a storage or service credential. | - `name` - `credential_id` - `credential_type` - `purpose` - `comment` - `credential_kind` - `workspace_id` - `metastore_id` |
| `deleteCredential` | User deletes a storage or service credential. | - `name_arg` - `workspace_id` - `metastore_id` |
| `getCredential` | User requests details about a storage or service credential. | - `credential_id` - `name_arg` - `credential_type` - `credential_kind` - `workspace_id` - `metastore_id` |
| `listCredentials` | User requests a list of storage and service credentials. | - `max_results` - `workspace_id` - `metastore_id` |
| `updateCredential` | User updates a storage or service credential. | - `name_arg` - `name` - `owner` - `workspace_id` - `metastore_id` |
| `validateCredential` | User validates a storage or service credential. | - `external_location_name` - `url` - `read_only` - `credential_name` - `workspace_id` - `metastore_id` |
| `createStorageLocation` | User creates a storage location. | - `storage_info` - `workspace_id` - `metastore_id` |
| `createMetastoreAssignment` | Admin assigns a metastore to a workspace. | - `input_workspace_id` - `input_metastore_id` - `metastore_id` |
| `deleteMetastoreAssignment` | Admin removes a metastore assignment from a workspace. | - `input_workspace_id` - `input_metastore_id` - `metastore_id` |
| `getCurrentMetastoreAssignment` | User requests current metastore assignment details. | - `workspace_id` - `metastore_id` |
| `enableSystemSchema` | Admin enables a system schema. | - `schema` - `metastore_id` - `workspace_id` |
| `disableSystemSchema` | Admin disables a system schema. | - `schema` - `metastore_id` - `workspace_id` |
| `listSystemSchemas` | User requests a list of system schemas. | - `metastore_id` - `workspace_id` |
| `getQuota` | User requests details about a resource quota. | - `quota_name` - `parent_full_name` - `parent_securable_type` - `workspace_id` - `metastore_id` |
| `listQuotas` | User requests a list of resource quotas. | - `max_results` - `workspace_id` - `metastore_id` |
| `getTableById` | User requests table details by table ID. | - `table_id` - `workspace_id` - `metastore_id` |
| `listDroppedTables` | User requests a list of dropped tables. | - `catalog_name` - `page_token` - `schema_name` - `max_results` - `workspace_id` - `metastore_id` |
| `tableExists` | User checks if a table exists. | - `full_name_arg` - `dependent` - `workspace_id` - `metastore_id` |
| `undropTable` | User restores a dropped table. | - `full_name_arg` - `workspace_id` - `metastore_id` |
| `updateTableToManaged` | User converts an external table to a managed table. | - `is_rollback_to_external` - `full_name_arg` - `entity_storage_location_id` - `workspace_id` - `metastore_id` |
| `listAllVolumesInMetastore` | User requests a list of all volumes in a metastore. | - `page_token` - `workspace_id` - `metastore_id` |
| `getArtifactAllowlist` | User requests details about the artifact allowlist. | - `artifact_type` - `workspace_id` - `metastore_id` |
| `setArtifactAllowlist` | User updates the artifact allowlist. | - `artifact_matchers` - `artifact_type` - `workspace_id` - `metastore_id` |
| `updateMLServingPermissions` | Service principal is granted permissions to deploy a model. | - `securable_kind` - `securable_type` - `version` - `operation` - `securable_full_name` - `service_principal_id` - `workspace_id` - `metastore_id` |
