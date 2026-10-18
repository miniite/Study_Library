---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/02_Design_Unity_Catalog_storage_archi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Design Unity Catalog storage architecture

[← Design workspace storage architecture](<01_Design_workspace_storage_architect.md>) · [Design access and authentication strategy →](<03_Design_access_and_authentication_s.md>) · section 2/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog metastores support three types of objects that determine how and where data is stored: managed, external, and foreign.

### Storage object types

**Managed objects**

For managed objects, a managed storage location specifies a location in cloud object storage for storing data for managed tables and managed volumes. You can associate a managed storage location with a metastore, catalog, or schema. Managed storage locations at lower levels in the hierarchy override storage locations defined at higher levels when managed tables or managed volumes are created.

Important

Relying on default locations is not recommended, as it can lead to unintended data co-location and complicate access control and lifecycle management. Explicitly define storage locations at the catalog or schema level.

**External objects**

External objects store their data in external locations. External locations associate Unity Catalog storage credentials with cloud object storage containers (for example, Amazon S3 buckets, Azure containers, or Google Cloud Storage buckets). External locations are used to:

- Define managed storage locations for catalogs and schemas.
- Define locations for external tables and external volumes.

**Foreign objects**

A foreign catalog specifies a connection to an external data system for accessing remote tables and schemas. You can associate a foreign catalog with metadata from external sources such as Hive Metastore, AWS Glue, or Snowflake Horizon. Foreign catalogs provide read-only access to the remote system's database objects, enabling you to query external tables and schemas through Unity Catalog without replicating the data.

### Cloud storage architecture

**Azure storage architecture**

On Azure Azure Databricks, a Unity Catalog metastore has:

- Zero or one ADLS storage container for managed tables at the metastore level.
- Zero or more ADLS storage containers for managed tables at the catalog or schema level.
- Zero or more ADLS storage containers for external tables.

Like workspaces, the ADLS storage containers can be in different Azure subscriptions. Azure Azure Databricks Access Connectors (managed identities) provide authentication for Unity Catalog to access storage containers.

### Storage isolation patterns

**Separate storage by environment**

Use different storage containers for development, staging, and production environments. This provides clear boundaries and prevents accidental production data access from lower environments.

**Separate storage by business unit**

When business units require complete data segregation for governance or billing purposes, use separate storage containers with separate storage credentials for each business unit.

**Separate storage by data domain**

In data mesh architectures, each domain should have its own storage containers managed by domain-specific storage credentials.

### Multi-region storage design

If multiple regions use Azure Databricks, storage architecture must account for data locality and cross-region access patterns:

- Deploy storage containers in the same region as the metastore for performance.
- Use Azure Databricks-managed (D2D) OpenSharing to share data between regions.
- Evaluate the frequency and volume of data access across regions to determine if data replication pipelines are needed.
- Consider egress costs when accessing data across regions.

Warning

Do not register shared tables as external tables in more than one metastore. The risk is that any changes to the schema, table properties, and comments that occur as a result of writes to metastore A will not register at all with metastore B. Tables in metastore B would have to be recreated to have the correct schema, and table properties and comments would be entirely disconnected. This can also cause consistency issues with the Delta Commit service. Use D2D OpenSharing for sharing data between metastores.
