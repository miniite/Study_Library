---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/04_Data_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Data management

[← Azure Databricks interfaces](<03_Azure_Databricks_interfaces.md>) · [Computation management →](<05_Computation_management.md>) · section 4/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the tools and logical objects used to organize and govern data on Azure Databricks. See [Database objects in Azure Databricks](<../../06_Data_guides/database_objects.md>).

### Unity Catalog

Unity Catalog is a unified governance solution for data and AI assets on Azure Databricks that provides centralized access control, auditing, lineage, and data discovery capabilities across Databricks workspaces. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).

### Catalog

Catalogs are the highest level container for organizing and isolating data on Azure Databricks. You can share catalogs across workspaces within the same region and account. See [What are catalogs in Azure Databricks?](<../../06_Data_guides/catalogs.md>).

### Schema

Schemas, also known as databases, are contained within catalogs and provide a more granular level of organization. They contain database objects and AI assets, such as volumes, tables, functions, and models. See [What are schemas in Azure Databricks?](<../../06_Data_guides/schemas.md>).

### Table

Tables organize and govern access to structured data. You query tables with Apache Spark SQL and Apache Spark APIs. See [Azure Databricks tables](<../../21_Tables/tables.md>).

### View

A view is a read-only object derived from one or more tables and views. Views save queries that are defined against tables. See [What is a view?](<../../06_Data_guides/views.md>).

### Volume

Volumes represent a logical volume of storage in a cloud object storage location and organize and govern access to non-tabular data. Databricks recommends using volumes for managing all access to non-tabular data on cloud object storage. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

### Delta tables

By default, all tables created in Azure Databricks are Delta tables. Delta tables are based on the [Delta Lake open source project](https://delta.io/), a framework for high-performance ACID table storage over cloud object stores. A Delta table stores data as a directory of files on cloud object storage and registers table metadata to the metastore within a catalog and schema.

### Metastore

Unity Catalog provides an account-level metastore that registers metadata about data, AI, and permissions about catalogs, schemas, and tables. See [Metastore](<../../27_Unity_Catalog/securable_objects/02_Metastore.md#metastore>).

Azure Databricks provides a legacy Hive metastore for customers that have not adopted Unity Catalog. See [Hive metastore table access control (legacy)](<../../27_Unity_Catalog/table_acls.md>).

### Catalog Explorer

Catalog Explorer allows you to explore and manage data and AI assets, including schemas (databases), tables, models, volumes (non-tabular data), functions, and registered ML models. You can use it to find data objects and owners, understand data relationships across tables, and manage permissions and sharing. See [What is Catalog Explorer?](<../../06_Data_guides/catalog_explorer.md>).

### DBFS root

Important

Storing and accessing data using DBFS root or DBFS mounts is a deprecated pattern and not recommended by Databricks. Instead, Databricks recommends using Unity Catalog to manage access to all data. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).

The DBFS root is a storage location available to all users by default. See [What is DBFS?](<../../06_Data_guides/dbfs.md>).
