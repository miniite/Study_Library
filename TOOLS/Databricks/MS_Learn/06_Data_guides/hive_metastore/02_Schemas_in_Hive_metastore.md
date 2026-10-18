---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore/02_Schemas_in_Hive_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore - Schemas in Hive metastore

[← How does Hive metastore data governance work?](<01_How_does_Hive_metastore_data_gover.md>) · [Managed tables in Hive metastore →](<03_Managed_tables_in_Hive_metastore.md>) · section 2/5 of [Database objects in the legacy Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the legacy Hive metastore, a schema is the highest level in the data object hierarchy.

There are some important differences between Unity Catalog and Hive metastore, including the following:

- You cannot create schemas in the Hive metastore using Catalog Explorer. You can view and edit permissions for schemas.
- Schemas created in the Hive metastore can use only alphanumeric ASCII characters and underscores in their names.
- Hive metastore allows you to declare a `LOCATION` for a schema during creation. This functions similarly to Unity Catalog managed storage locations, with the following behavioral differences:
  - If you don't provide a location, the default location `/user/hive/warehouse/<schema-name>` is used. This location is on the DBFS root, which is not recommended for storing any production data.
  - The provided path can be any cloud storage location available to the user that creates the schema, including cloud URIs, DBFS root, and DBFS mounts.
  - Access to the location is not managed by Hive metastore.
  - Deleting a schema in the Hive metastore causes all files in that schema location to be deleted recursively, regardless of the table type (managed or external).

To avoid accidental data loss, Databricks recommends the following when you work with Hive metastore schema locations:

- Don't assign a schema location that already contains data.
- Don't create an external table in a schema location.
- Don't share a location among multiple schemas.
- Don't assign a schema location that overlaps another schema location. In other words, don't use a path that is a child of another schema location.
- Don't assign a schema location that overlaps the location of an external table.
