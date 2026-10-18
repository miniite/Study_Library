---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/75_Account_level_services_OpenSharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - OpenSharing events

[← Account-level services - Lineage tracking events](<74_Account_level_services_Lineage_tra.md>) · [Account-level services - Clean Rooms events →](<76_Account_level_services_Clean_Rooms.md>) · section 75/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 75/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

OpenSharing events are broken up into two sections: events recorded in the data provider's account and events recorded in the data recipient's account.

To learn how to use audit logs to monitor OpenSharing events, see [Audit and monitor data sharing](<../../10_Data_sharing/audit_logs.md>).

#### OpenSharing provider events

These audit log events are logged in the provider's account. Actions that are performed by recipients start with the `deltaSharing` prefix. Each of these logs also includes `request_params.metastore_id`, which is the metastore that manages the shared data, and `userIdentity.email`, which is the ID of the user who initiated the activity.

These events are logged under the `service_name` of `unityCatalog`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `deltaSharingListShares` | A data recipient requests a list of shares. | - `options`: The pagination options provided with this request. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingGetShare` | A data recipient requests details about a shares. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListSchemas` | A data recipient requests a list of shared schemas. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `options`: The pagination options provided with this request. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListAllTables` | A data recipient requests a list of all shared tables. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListTables` | A data recipient requests a list of shared tables. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `options`: The pagination options provided with this request. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingGetTableMetadata` | A data recipient requests a details about a table's metadata. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `schema`: The name of the schema. - `name`: The name of the table. - `predicateHints`: The predicates included in the query. - `limitHints`: The maximum number of rows to return. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingGetTableVersion` | A data recipient requests a details about a table version. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `schema`: The name of the schema. - `name`: The name of the table. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingQueryTable` | Logged when a data recipient queries a shared table. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `schema`: The name of the schema. - `name`: The name of the table. - `predicateHints`: The predicates included in the query. - `limitHints`: The maximum number of rows to return. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingQueryTableChanges` | Logged when a data recipient queries change data for a table. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `schema`: The name of the schema. - `name`: The name of the table. - `cdf_options`: Change data feed options. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingQueriedTable` | Logged after a data recipient gets a response to their query. The `response.result` field includes more information on the recipient's query (see [Audit and monitor data sharing](<../../10_Data_sharing/audit_logs.md>)) | - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingQueriedTableChanges` | Logged after a data recipient gets a response to their query. The `response.result` field includes more information on the recipient's query (see [Audit and monitor data sharing](<../../10_Data_sharing/audit_logs.md>)). | - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListNotebookFiles` | A data recipient requests a list of shared notebook files. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingQueryNotebookFile` | A data recipient queries a shared notebook file. | - `file_name`: The name of the notebook file. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListFunctions` | A data recipient requests a list of functions in a parent schema. | - `share`: The name of the share. - `schema`: The name of the parent schema of the function. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListAllFunctions` | A data recipient requests a list of all shared functions. | - `share`: The name of the share. - `schema`: The name of the parent schema of the function. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListFunctionVersions` | A data recipient requests a list of function versions. | - `share`: The name of the share. - `schema`: The name of the parent schema of the function. - `function`: The name of the function. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListVolumes` | A data recipient requests a list of shared volumes in a schema. | - `share`: The name of the share. - `schema`: The parents schema of the volumes. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `deltaSharingListAllVolumes` | A data recipient requests all shared volumes. | - `share`: The name of the share. - `recipient_name`: Indicates the recipient executing the action. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, true if the request was denied and false if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `updateMetastore` | Provider updates their metastore. | - `delta_sharing_scope`: Values can be `INTERNAL` or `INTERNAL_AND_EXTERNAL`. - `delta_sharing_recipient_token_lifetime_in_seconds`: If present, indicates that the recipient token lifetime was updated. |
| `createRecipient` | Provider creates a data recipient. | - `name`: The name of the recipient. - `comment`: The comment for the recipient. - `ip_access_list.allowed_ip_addresses:` Recipient IP address allowlist. |
| `deleteRecipient` | Provider deletes a data recipient. | - `name`: The name of the recipient. |
| `getRecipient` | Provider requests details about a data recipient. | - `name`: The name of the recipient. |
| `listRecipients` | Provider requests a list of all their data recipients. | none |
| `rotateRecipientToken` | Provider rotates a recipient's token. | - `name`: The name of the recipient. - `comment`: The comment given in the rotation command. |
| `updateRecipient` | Provider updates a data recipient's attributes. | - `name`: The name of the recipient. - `updates`: A JSON representation of recipient attributes that were added or removed from the share. |
| `createShare` | Provider updates a data recipient's attributes. | - `name`: The name of the share. - `comment`: The comment for the share. |
| `deleteShare` | Provider updates a data recipient's attributes. | - `name`: The name of the share. |
| `getShare` | Provider requests details about a share. | - `name`: The name of the share. - `include_shared_objects`: Whether the share's table names were included in the request. |
| `updateShare` | Provider adds or removes data assets from a share. | - `name`: The name of the share. - `updates`: A JSON representation of data assets that were added or removed from the share. Each item includes `action` (add or remove), `name` (the actual name of the table), `shared_as` (the name the asset was shared as, if different from the actual name), and `partition_specification` (if a partition specification was provided). |
| `listShares` | Provider requests a list of their shares. | none |
| `getSharePermissions` | Provider requests details on a share's permissions. | - `name`: The name of the share. |
| `updateSharePermissions` | Provider updates a share's permissions. | - `name`: The name of the share. - `changes`: A JSON representation of the updated permissions. Each change includes `principal` (the user or group to whom permission is granted or revoked), `add` (the list of permissions that were granted), and `remove` (the list of permissions that were revoked). |
| `getRecipientSharePermissions` | Provider requests details about a recipient's share permissions. | - `name`: The name of the share. |
| `getActivationUrlInfo` | Provider requests details about activity on their activation link. | - `recipient_name`: The name of the recipient who opened the activation URL. - `is_ip_access_denied`: None if there is no IP access list configured. Otherwise, `true` if the request was denied and `false` if the request was not denied. `sourceIPaddress` is the recipient IP address. |
| `generateTemporaryVolumeCredential` | Temporary credential is generated for the recipient to access a shared volume. | - `share_name`: The name of the share through which the recipient requests. - `share_id`: The ID of the share. - `share_owner`: The owner of the share. - `recipient_name`: The name of the recipient who requests the credential. - `recipient_id`: The ID of the recipient. - `volume_full_name`: The full 3-level name of the volume. - `volume_id`: The ID of the volume. - `volume_storage_location`: The cloud path of the volume root. - `operation`: Either `READ_VOLUME` or `WRITE_VOLUME`. For volume sharing, only `READ_VOLUME` is supported. - `credential_id`: The ID of the credential. - `credential_type`: The type of the credential. Value is either `StorageCredential` or `ServiceCredential`. - `credential_kind`: The method used to authorize access. - `workspace_id`: Value is always `0` when the request is for shared volumes. |
| `generateTemporaryTableCredential` | Temporary credential is generated for the recipient to access a shared table. | - `share_name`: The name of the share through which the recipient requests. - `share_id`: The ID of the share. - `share_owner`: The owner of the share. - `recipient_name`: The name of the recipient who requests the credential. - `recipient_id`: The ID of the recipient. - `table_full_name`: The full 3-level name of the table. - `table_id`: The ID of the table. - `table_url`: The cloud path of the table root. - `operation`: Either `READ` or `READ_WRITE`. - `credential_id`: The ID of the credential. - `credential_type`: The type of the credential. Value is either `StorageCredential` or `ServiceCredential`. - `credential_kind`: The method used to authorize access. - `workspace_id`: Value is always `0` when the request is for shared tables. |
| `createRecipientOidcPolicy` | Provider creates an OIDC federation policy for a recipient. | - `recipient_name` - `policy` |
| `deleteRecipientPolicy` | Provider deletes a recipient policy. | - `recipient_name` - `name` - `workspace_id` - `metastore_id` |
| `getRecipientOidcPolicy` | Provider requests details about a recipient's OIDC federation policy. | - `recipient_name` - `name` - `workspace_id` - `metastore_id` |
| `getRecipientPropertiesByDependentId` | Provider requests recipient properties for a dependent object. | - `dependent` - `property_keys` - `workspace_id` - `metastore_id` |
| `listRecipientOidcPolicies` | Provider requests a list of OIDC federation policies for a recipient. | - `recipient_name` - `workspace_id` - `metastore_id` |
| `reconnectRecipientAccount` | Provider reconnects a Databricks-to-Databricks recipient account. | - `recipient` - `metastore_id` |
| `retrieveRecipientToken` | Recipient retrieves their bearer token for Databricks-to-Open sharing authentication. | - `recipient_name` - `is_ip_access_denied` - `metastore_id` |
| `deltaSharingGetQueryInfo` | Provider requests query information for a shared table. | - `name` - `recipient_authentication_type` - `recipient_global_metastore_id` - `recipient_name` - `share_id` - `user_agent` - `is_ip_access_denied` - `share` - `schema` - `query_id` - `share_name` - `recipient_id` - `workspace_id` - `metastore_id` |
| `deltaSharingReconciliation` | OpenSharing performs reconciliation for a shared table. | - `tableType` - `tableDataSourceFormat` - `tableUrl` - `schemaId` - `tableFullName` - `accountId` - `metastoreId` - `securableId` - `catalogId` - `opType` - `workspace_id` - `metastore_id` |
| `addShareToCatalog` | Recipient mounts a share to a catalog. | - `catalog_name` - `provider_name` - `share_name` - `workspace_id` - `metastore_id` |
| `listSharesInCatalog` | User requests a list of shares mounted in a catalog. | - `catalog_name` - `workspace_id` - `metastore_id` |
| `removeShareFromCatalog` | Recipient unmounts a share from a catalog. | - `catalog_name` - `provider_name` - `share_name` - `workspace_id` - `metastore_id` |
| `listProviderShareAssets` | User requests a list of assets in a provider's share. | - `provider_name_arg` - `share_name_arg` - `workspace_id` - `metastore_id` |
| `listInboundSharedNotebookFiles` | Recipient requests a list of notebook files shared in a catalog. | - `catalog_name` - `workspace_id` - `metastore_id` |
| `getInboundSharedNotebookFile` | Recipient requests details about a shared notebook file. | - `catalog_name` - `notebook_file_name_arg` - `workspace_id` - `metastore_id` |
| `listSharedCatalogs` | Provider requests a list of shared catalogs. | - `provider_ids` - `workspace_id` - `metastore_id` |

#### OpenSharing recipient events

These events are logged in the data recipient's account. These events record recipient access of shared data and AI assets, along with events associated with the management of providers. Each of these events also includes the following request parameters:

- `recipient_name`: The name of the recipient in the data provider's system.
- `metastore_id`: The name of the metastore in the data provider's system.
- `sourceIPAddress`: The IP address where the request originated.

These events are logged under the `service_name` of `unityCatalog`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `deltaSharingProxyGetTableVersion` | A data recipient requests details on a shared table version. | - `share_name`: The name of the share. - `catalog_name`: The name of the catalog mounted to the share. - `schema`: The name of the table's parent schema. - `name`: The name of the table. |
| `deltaSharingProxyGetTableMetadata` | A data recipient requests details on a shared table's metadata. | - `share_name`: The name of the share. - `catalog_name`: The name of the catalog mounted to the share. - `schema`: The name of the table's parent schema. - `name`: The name of the table. |
| `deltaSharingProxyQueryTable` | A data recipient queries a shared table. | - `share_name`: The name of the share. - `catalog_name`: The name of the catalog mounted to the share. - `schema`: The name of the table's parent schema. - `name`: The name of the table. - `limitHints`: The maximum number of rows to return. - `predicateHints`: The predicates included in the query. - `version`: Table version, if change data feed is enabled. |
| `deltaSharingProxyQueryTableChanges` | A data recipient queries change data for a table. | - `share_name`: The name of the share. - `catalog_name`: The name of the catalog mounted to the share. - `schema`: The name of the table's parent schema. - `name`: The name of the table. - `cdf_options`: Change data feed options. |
| `createProvider` | A data recipient creates a provider object. | - `name`: The name of the provider. - `comment`: The comment for the provider. |
| `updateProvider` | A data recipient updates a provider object. | - `name`: The name of the provider. - `updates`: A JSON representation of provider attributes that were added or removed from the share. Each item includes `action` (add or remove) and can include `name` (the new provider name), `owner` (new owner), and `comment`. |
| `deleteProvider` | A data recipient deletes a provider object. | - `name`: The name of the provider. |
| `getProvider` | A data recipient requests details about a provider object. | - `name`: The name of the provider. |
| `listProviders` | A data recipient requests a list of providers. | none |
| `activateProvider` | A data recipient activates a provider object. | - `name`: The name of the provider. |
| `listProviderShares` | A data recipient requests a list of a provider's shares. | - `name`: The name of the provider. |

#### OpenSharing external Iceberg client events

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These events are logged at the account level for external Iceberg clients accessing shared data using the Apache Iceberg REST Catalog API. To learn more, see [Enable sharing to external Iceberg clients](<../../10_Data_sharing/create_share/_index.md>).

These events are logged when external Iceberg clients (such as Snowflake or other non-Databricks systems) access shared data.

These events are logged under the `service_name` of `dataSharing`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `icebergGetConfig` | An external Iceberg client requests configuration information. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
| `icebergListNamespaces` | An external Iceberg client requests a list of namespaces. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
| `icebergGetNamespace` | An external Iceberg client requests details about a namespace. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
| `icebergListTables` | An external Iceberg client requests a list of tables in a namespace. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
| `icebergLoadTable` | An external Iceberg client loads table metadata. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
| `icebergReportMetrics` | An external Iceberg client reports metrics. | - `recipient_id` - `recipient_name` - `recipient_authentication_type` - `user_agent` - `share_id` - `share_name` - `namespace_name` - `table_name` - `metastore_id` |
