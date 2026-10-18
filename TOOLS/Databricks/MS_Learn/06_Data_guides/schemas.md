---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/schemas/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are schemas in Azure Databricks?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/schemas/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about schemas (databases) in Azure Databricks and how they work in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/schemas/](https://learn.microsoft.com/en-us/azure/databricks/schemas/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, a schema is a child of a [catalog](<catalogs.md>) and can contain tables, views, volumes, models, and functions. Schemas provide more granular categories of data organization than catalogs.

This page describes the role of schemas in the Azure Databricks data object hierarchy in Unity Catalog.

For information on schemas in the legacy workspace-local Hive metastore, see [Database objects in the legacy Hive metastore](<hive_metastore/_index.md>).

## What is a schema?

**In Unity Catalog**, a schema is the second level of Unity Catalog's three-level namespace (`catalog.schema.table-etc`).

![Unity Catalog object model diagram, focused on schema](<../_media/object_model_schema_8bae9a_624e6a.png>)

A schema organizes data and AI assets into logical categories that are more granular than catalogs. Typically a schema represents a single use case, project, or team sandbox. Regardless of category type, schemas are a useful tool for managing data access control and improving data discoverability.

Note

In Azure Databricks, schemas are sometimes called databases. For example, `CREATE DATABASE` is an alias for `CREATE SCHEMA`. This terminology differs from that of some relational database systems in which a database is a collection of schemas.

Note

Every Unity Catalog catalog automatically includes an `INFORMATION_SCHEMA`, a system-provided schema of read-only metadata views that describe the catalog's objects. It is separate from any user-created schemas and the name is reserved. See [Information schema](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-information-schema).

For more information about the data object hierarchy in Unity Catalog, see [What are database objects in Azure Databricks?](<database_objects.md#object-model>).

## Managed locations for schemas

In Unity Catalog you can physically isolate the data for all managed tables and managed volumes in a schema from that of other schemas in a catalog by specifying a *managed storage location* for the schema. This is entirely optional. If you don't specify a managed storage location for the schema, data resides in the catalog's managed storage location (and if none is defined for the catalog, it resides in the metastore's managed storage location). See [Specify a managed storage location in Unity Catalog](<managed_storage.md>).

Data isolation for *external tables and volumes* depends on how you manage the data in your cloud storage. It is independent of the schema's managed location.

## Next steps

- [Create schemas](<create_schema.md>)
- [Manage schemas](<manage_schema.md>)
