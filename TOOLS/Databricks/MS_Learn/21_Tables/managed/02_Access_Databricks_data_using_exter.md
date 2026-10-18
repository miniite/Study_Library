---
id: "TOOLS/Databricks/MS_Learn/21_Tables/managed/02_Access_Databricks_data_using_exter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog managed tables for Delta Lake and Apache Iceberg - Access Databricks data using external systems

[← Benefits of Unity Catalog managed tables](<01_Benefits_of_Unity_Catalog_managed.md>) · [Create a managed table →](<03_Create_a_managed_table.md>) · section 2/4 of [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Unity Catalog managed tables are the default table type in Azure Databricks, with automatic storage optimization, maintenance, and governed access for Delta Lake and Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/managed](https://learn.microsoft.com/en-us/azure/databricks/tables/managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed tables support [interoperability](<../../06_Data_guides/external_access.md>) by allowing access from Delta Lake and Apache Iceberg clients.

Through open APIs and credential vending, Unity Catalog enables external engines such as Trino, DuckDB, Apache Spark, Daft, and Iceberg REST catalog-integrated engines, such as Dremio, to access managed tables. For external clients that don't support open APIs, you can use [Compatibility Mode](<../../06_Data_guides/compatibility_mode/_index.md>) to read managed tables using any Delta Lake or Apache Iceberg client. [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>), an open source protocol, enables secure, governed data sharing with external partners and platforms.

See [integrations](<../../06_Data_guides/integrations.md>) for a list of supported external engines, or check your engine's documentation if it's not included in this list.

The following open APIs allow external systems to access Unity Catalog managed tables:

- **Unity REST API** has read, write, and create access for Delta Lake clients to managed Delta Lake tables.
- **Iceberg REST Catalog (IRC)** has read, write, and create access for Apache Iceberg clients to managed tables using Apache Iceberg and read-only access to Delta Lake tables with Apache Iceberg reads enabled.

Both APIs support [credential vending](<../../06_Data_guides/credential_vending.md>), which provides temporary, scoped credentials that inherit the privileges of the requesting Azure Databricks principal, maintaining governance and security controls.

[OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) is an open source protocol that allows secure and governed data access to external partners and platforms. You can use OpenSharing to grant partners temporary, read-only access.

All reads and writes to managed tables must use table names and catalog and schema names where they exist. For example, `catalog_name.schema_name.table_name`. Path-based access to Unity Catalog managed tables is not supported (except in [Compatibility Mode](<../../06_Data_guides/compatibility_mode/_index.md>)) because it bypasses Unity Catalog access controls and prevents managed table features from working properly.
