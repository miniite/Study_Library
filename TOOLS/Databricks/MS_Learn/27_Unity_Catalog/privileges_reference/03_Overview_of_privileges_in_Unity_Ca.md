---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/03_Overview_of_privileges_in_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Overview of privileges in Unity Catalog

[← What privileges apply to each securable object?](<02_What_privileges_apply_to_each_secu.md>) · [Detailed Unity Catalog privileges reference →](<04_Detailed_Unity_Catalog_privileges.md>) · section 3/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the capability each Unity Catalog privilege grants. For full descriptions, see [Detailed Unity Catalog privileges reference](#privilege-descriptions).

| Privilege | Allows you to |
| --- | --- |
| [ACCESS](#access) | Use a [service credential](<../securable_objects/14_Service_credential.md#service-credential>) to access an external service. |
| [ALL PRIVILEGES](#all-privileges) | Perform all capabilities on an object and its children. `ALL PRIVILEGES` does not include the `EXTERNAL USE SCHEMA`, `EXTERNAL USE LOCATION`, `MANAGE`, or `READ METADATA` privileges. |
| [APPLY TAG](#apply-tag) | Add and edit tags on an object. For [tables](<../securable_objects/05_Table.md#table>) and [views](<../securable_objects/06_View.md#view>), also enables column tagging. For registered [models](<../securable_objects/08_Function.md#model>), also enables version tagging. |
| [BROWSE](#browse) | Discover objects, view their metadata, and request access to them without needing `USE CATALOG` or `USE SCHEMA`. Granted at the catalog level. |
| [CREATE CATALOG](#create-catalog) | Create a [catalog](<../securable_objects/03_Catalog.md#catalog>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE CLEAN ROOM](#create-clean-room) | Create a [clean room](<../securable_objects/15_Connection.md#clean-room>) for multi-party collaboration without sharing underlying data. |
| [CREATE CONNECTION](#create-connection) | Create a [connection](<../securable_objects/15_Connection.md#connection>) to an external database for Lakehouse Federation. |
| [CREATE EXTERNAL LOCATION](#create-external-location) | Create an [external location](<../securable_objects/13_External_location.md#external-location>) that associates a cloud storage path with a [storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>). Required on both the [metastore](<../securable_objects/02_Metastore.md#metastore>) and the storage credential. |
| [CREATE EXTERNAL METADATA](#create-external-metadata) | Create [external metadata](<../securable_objects/13_External_location.md#external-metadata>) objects for use in custom data lineage configurations. |
| [CREATE EXTERNAL TABLE](#create-external-table) | Create external tables at a specific cloud storage path using an [external location](<../securable_objects/13_External_location.md#external-location>) or [storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>). |
| [CREATE EXTERNAL VOLUME](#create-external-volume) | Create external [volumes](<../securable_objects/07_Volume.md#volume>) using an [external location](<../securable_objects/13_External_location.md#external-location>). |
| [CREATE FEATURE](#create-feature) | Create a [feature](<../securable_objects/11_Feature.md#feature>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE FOREIGN CATALOG](#foreign-catalog) | Create foreign [catalogs](<../securable_objects/03_Catalog.md#catalog>) using a Lakehouse Federation [connection](<../securable_objects/15_Connection.md#connection>). |
| [CREATE FOREIGN SECURABLE](#create-foreign-securable) | Specify authorized cloud storage paths when creating a foreign [catalog](<../securable_objects/03_Catalog.md#catalog>). |
| [CREATE FUNCTION](#function) | Create [functions](<../securable_objects/08_Function.md#function>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE MANAGED STORAGE](#create-managed-storage) | Set a custom storage location for managed tables at the [catalog](<../securable_objects/03_Catalog.md#catalog>) or [schema](<../securable_objects/04_Schema.md#schema>) level, overriding the [metastore](<../securable_objects/02_Metastore.md#metastore>) default. |
| [CREATE MATERIALIZED VIEW](#create-materialized-view) | Create [materialized views](<../securable_objects/06_View.md#materialized-view>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE MODEL](#create-model) | Create MLflow registered [models](<../securable_objects/08_Function.md#model>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE MODEL VERSION](#create-model-version) | Register a new version of an existing MLflow registered [model](<../securable_objects/08_Function.md#model>). |
| [CREATE PROVIDER](#create-provider) | Create an OpenSharing [provider](<../securable_objects/15_Connection.md#provider>) object in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE RECIPIENT](#create-recipient) | Create an OpenSharing [recipient](<../securable_objects/15_Connection.md#recipient>) object in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE SCHEMA](#create-schema) | Create a [schema](<../securable_objects/04_Schema.md#schema>) in a [catalog](<../securable_objects/03_Catalog.md#catalog>). |
| [CREATE SECRET](#create-secret) | Create a secret in a [schema](<../securable_objects/04_Schema.md#schema>). Granted at the [catalog](<../securable_objects/03_Catalog.md#catalog>) or [schema](<../securable_objects/04_Schema.md#schema>) level. |
| [CREATE SERVICE](#create-service) | Create a service (model service, model provider service, MCP service, or agent service) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE SERVICE CREDENTIAL](#service-credential) | Create a [service credential](<../securable_objects/14_Service_credential.md#service-credential>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE SHARE](#create-share) | Create an OpenSharing [share](<../securable_objects/15_Connection.md#share>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE STORAGE CREDENTIAL](#storage-credential) | Create a [storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>). |
| [CREATE TABLE](#create-table) | Create [tables](<../securable_objects/05_Table.md#table>) or [views](<../securable_objects/06_View.md#view>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [CREATE VOLUME](#create-volume) | Create [volumes](<../securable_objects/07_Volume.md#volume>) in a [schema](<../securable_objects/04_Schema.md#schema>). |
| [DELETE](#delete) | Delete data from a [table](<../securable_objects/05_Table.md#table>). |
| [EXECUTE](#execute) | Invoke a [function](<../securable_objects/08_Function.md#function>) or load a registered [model](<../securable_objects/08_Function.md#model>) for inference. Also lets you view function definitions and model metadata. |
| [EXECUTE CLEAN ROOM TASK](#execute-clean-room-task) | Run notebooks and view details in a [clean room](<../securable_objects/15_Connection.md#clean-room>). |
| [EXTERNAL USE LOCATION](#external-use-location) | Obtain a temporary credential to access a Unity Catalog [external location](<../securable_objects/13_External_location.md#external-location>) from an external processing engine. |
| [EXTERNAL USE SCHEMA](#external-use-schema) | Obtain a temporary credential to access Unity Catalog tables from an external processing engine via open APIs or Iceberg REST APIs. |
| [INSERT](#insert) | Add new data to a [table](<../securable_objects/05_Table.md#table>). |
| [MANAGE](#manage) | Manage privileges, transfer ownership, rename, and drop an object. |
| [MANAGE ACCESS CONTROL](#manage-access-control) | Manage privileges, ownership, and access control policies on an object. A child of `MANAGE`. This privilege can be denied through an [ABAC DENY policy](<../deny_policies/_index.md>), but not granted. |
| [MANAGE ALLOWLIST](#manage-allowlist) | Add or modify allowed paths for init scripts, JARs, and Maven coordinates on Unity Catalog-enabled clusters. |
| [MODIFY](#modify) | Insert, update, and delete data in a [table](<../securable_objects/05_Table.md#table>). |
| [MODIFY CLEAN ROOM](#modify-clean-room) | Update a [clean room](<../securable_objects/15_Connection.md#clean-room>)'s data assets, notebooks, and comments. |
| [READ FEATURE](#read-feature) | Read a [feature](<../securable_objects/11_Feature.md#feature>)'s metadata and materialized data, and use it for model inference and training. |
| [READ FILES](#read-files) | Read files directly from a cloud storage path configured as an [external location](<../securable_objects/13_External_location.md#external-location>). |
| [READ METADATA](#read-metadata) | View all owner-visible metadata for an object, including permissions, row filters, column masks, and ABAC policies, without the ability to modify it or read its data. A child of `MANAGE`. |
| [READ SECRET](#read-secret) | Retrieve a secret value from a notebook or job. |
| [READ VOLUME](#read-volume) | Read files and directories stored inside a [volume](<../securable_objects/07_Volume.md#volume>). |
| [REFERENCE SECRET](#reference-secret) | Reference a secret from a Unity Catalog object without giving the user access to the value. |
| [REFRESH](#refresh) | Manually trigger a refresh of a [materialized view](<../securable_objects/06_View.md#materialized-view>). |
| [SELECT](#select) | Query data from a [table](<../securable_objects/05_Table.md#table>), [view](<../securable_objects/06_View.md#view>), [materialized view](<../securable_objects/06_View.md#materialized-view>), or OpenSharing [share](<../securable_objects/15_Connection.md#share>). |
| [SET SHARE PERMISSION](#set-share-permission) | Grant an OpenSharing [recipient](<../securable_objects/15_Connection.md#recipient>) access to a [share](<../securable_objects/15_Connection.md#share>). |
| [UPDATE](#update) | Modify existing data in a [table](<../securable_objects/05_Table.md#table>). |
| [USE CATALOG](#use-catalog) | Required to interact with any object inside a [catalog](<../securable_objects/03_Catalog.md#catalog>). Does not itself grant access to data. |
| [USE CONNECTION](#use-connection) | List and view [connection](<../securable_objects/15_Connection.md#connection>) details. Required to use `remote_query` against an external database. |
| [USE MARKETPLACE ASSETS](#use-marketplace-assets) | Get or request access to data products shared in Databricks Marketplace. |
| [USE PROVIDER](#use-provider) | View OpenSharing [providers](<../securable_objects/15_Connection.md#provider>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>) and mount shared [catalogs](<../securable_objects/03_Catalog.md#catalog>) as a [recipient](<../securable_objects/15_Connection.md#recipient>) user. |
| [USE RECIPIENT](#use-recipient) | View OpenSharing [recipients](<../securable_objects/15_Connection.md#recipient>) and their [shares](<../securable_objects/15_Connection.md#share>) as a provider user. |
| [USE SCHEMA](#use-schema) | Required to interact with any object inside a [schema](<../securable_objects/04_Schema.md#schema>). Does not itself grant access to data. |
| [USE SHARE](#use-share) | View OpenSharing [shares](<../securable_objects/15_Connection.md#share>) and their assets as a provider user. |
| [WRITE FILES](#write-files) | Write files directly to a cloud storage path configured as an [external location](<../securable_objects/13_External_location.md#external-location>). |
| [WRITE SECRET](#write-secret) | Update a secret value. |
| [WRITE VOLUME](#write-volume) | Add, modify, or delete files inside a [volume](<../securable_objects/07_Volume.md#volume>). |
