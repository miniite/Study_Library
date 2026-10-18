---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/07_Requirements_and_feature_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - Requirements and feature support

[← Frequently asked questions](<06_Frequently_asked_questions.md>) · [overview ↑](<_index.md>) · section 7/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the services and features that are supported by Hive metastore federation. In some cases, unsupported services or features are also listed. In these tables, “HMS” stands for Hive metastore.

| Category | Supported | Not supported |
| --- | --- | --- |
| Metastores | - Legacy workspace Hive metastores (internal to Databricks) - External metastores on Apache Hive version 0.13, 2.3, and 3.1 - MySQL, SQL Server, or Postgres |  |
| Operations | - Internal Databricks HMS: supports read and write operations for   `OPTIMIZE`, `VACUUM`, and `ANALYZE TABLE`. - External HMS: supports read-only operations for   `OPTIMIZE` and `VACUUM`. `ANALYZE TABLE` is not supported. |  |
| Hive metastore data assets | - Managed and external tables in Hive metastore   This includes tables in all data formats listed in [File formats for external tables](<../../21_Tables/external.md#formats>), with the addition of Iceberg tables (in federated external Hive metastores only). Iceberg support is Public Preview. See [Limitations](<../../21_Tables/iceberg/_index.md>). - Schemas - Views - Hive SerDe tables - Accessing shallow clones registered in the Hive metastore through a foreign catalog (Public Preview). See  [Working with shallow clones](#shallow). - Defining new shallow clones in the foreign catalog (Public Preview) | - Hive functions and UDFs - JDBC-backed tables - OpenSharing shared tables |
| Storage | - Azure Data Lake Storage - Tables that reference DBFS mount locations, including DBFS root - Tables whose paths overlap with other HMS table paths defined in external locations - [Firewall support for the workspace storage account](<../../26_Security_compliance/firewall_support/_index.md>) | - HMS tables whose paths overlap with native Unity Catalog object paths - Access to tables in DBFS root or mount locations registered in an external HMS - Access to tables in DBFS root or mount locations from any workspace other than the one in which the internal HMS is defined |
| Compute types | - Standard access mode compute (formerly shared access mode) - Dedicated access mode compute (formerly single user access mode) - Serverless (all) - SQL warehouses (all) - Databricks Container Services (DCS): Requires setting `spark.databricks.unityCatalog.hms.federation.enabled true` in the Spark config | No isolation clusters |
| Compute versions | - All Databricks SQL channels - All Lakeflow pipelines channels - Databricks Runtime 13.3 LTS - Databricks Runtime 14.3 LTS - Databricks Runtime 15.1 and above - Databricks Runtime 16.2 and above for Iceberg support (Public Preview) |  |
| Unity Catalog features | - Unity Catalog privilege model - Row filters and column masks - Auditing - Downstream lineage - Table search - Cross-workspace access (except DBFS root and mounts) - Data access limited to defined external locations | - OpenSharing - Data quality monitoring - AI Search - Online tables - Some feature store functionality, including feature store creation, model serving creation, feature spec creation, model logging and batch scoring - You cannot write Lakeflow pipelines materialized views and streaming tables into a foreign catalog, but you can use foreign tables and views as a source for Lakeflow pipelines materialized views and streaming tables. - Auto-migration of legacy table ACLs to Unity Catalog privileges for the federated catalog. [UCX](<../../27_Unity_Catalog/ucx/_index.md>) can help with this. |

### Working with shallow clones

Important

Shallow clone support is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Hive metastore federation supports the creation of shallow clones from tables registered in Hive metastore, with the following caveats:

- When you read the shallow clone from a Hive metastore federated catalog, the clone has a `DEGRADED` provisioning state. This indicates that the shallow clone uses the Hive permission model, which requires the user who reads from the shallow clone table to have the `SELECT` privilege on both the shallow clone and the base table.

  To upgrade the shallow clone to be consistent with the Unity Catalog permission model, the table owner must run `REPAIR TABLE <table> SYNC METADATA`. After the command is run, the table's provisioning state changes to `ACTIVE` and permissions are controlled by Unity Catalog thereafter. Subsequent reads on the shallow clone require `SELECT` only on the shallow clone itself, as long as the command is run on compute that supports Unity Catalog.
- Shallow clones that are created in DBFS or based on tables that are mounted in DBFS are not supported.

## Limitations

- You cannot query federated tables where table files are stored outside the federated table’s location. These could include tables where partitions are stored outside the table location, or in the case of Avro tables, where the schema is referenced using the `avro.schema.url` table property. When querying such tables, an `UNAUTHORIZED_ACCESS` or `AccessDeniedException` exception may be thrown.
