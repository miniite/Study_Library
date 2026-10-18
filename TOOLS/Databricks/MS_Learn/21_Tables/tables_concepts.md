---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tables_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tables-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks tables concepts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/tables-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Core concepts and foundational information about table types, storage formats, and Unity Catalog integration in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tables-concepts](https://learn.microsoft.com/en-us/azure/databricks/tables/tables-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports three primary table types (managed, external, and foreign) and two open storage formats (Delta Lake and Apache Iceberg). Choosing the right combination determines how data is stored, governed, and optimized.

A Azure Databricks table resides in a schema and contains rows of data. The default table type created in Azure Databricks is a Unity Catalog managed table.

## Storage formats

Storage formats define how data is physically structured and tracked in object storage.

Azure Databricks supports two primary open table storage formats:

- **[Delta Lake](<delta/_index.md>)** is the default storage format for managed and external tables in Azure Databricks. Delta is also supported for foreign tables.
- **[Apache Iceberg](<iceberg/_index.md>)** is supported for managed and foreign tables in Azure Databricks. This format is useful when you're integrating with the Iceberg ecosystem.

Both formats add a transactional storage layer that tracks metadata and supports Atomicity, Consistency, Isolation, and Durability (ACID) compliance, time travel, and other features.

## Table types

Table types in Azure Databricks define how data is owned and accessed.

Azure Databricks supports three primary table types. Table types are determined by which catalog owns and manages the underlying data files, as described in the following table:

| Table type | Managing catalog | Read/write support | Performance optimization | Storage cost optimization |
| --- | --- | --- | --- | --- |
| [Managed](<managed/_index.md>) | Unity Catalog | Yes | Yes | Yes |
| Temporary | None (session-scoped managed table) | Yes | Yes | Yes |
| [External](<external.md>) | None (files only) | Yes | Manual only | Manual only |
| [Foreign](<foreign.md>) | An external system or catalog service | Read only | No | No |

For information on how to select the correct table type for your use case, see [Select a table type](#select-type).

### Managed tables

For managed tables, Unity Catalog manages both the data files and the table metadata. The data files are stored in Unity Catalog's managed storage location in cloud storage. Unity Catalog managed tables are the default when you create tables in Azure Databricks.

Databricks recommends that you use managed tables whenever you create a new table. Managed tables automatically implement performance improvements, reduce storage and compute costs, and enable access for external systems, such as Trino. See [Managed tables](<managed/_index.md>).

The following example shows a managed table named `prod.people_ops_employees` that contains data about five employees:

![Example table containing employee data](<../_media/example_table_405b42_fd0859.png>)

### External tables

External tables, sometimes called *unmanaged tables*, reference data stored in an external storage system such as cloud object storage. Azure Databricks registers the table metadata but doesn't manage the underlying data files. Unity Catalog supports external tables in several formats, including Delta Lake, which allows you to read them with external systems. See [External tables](<external.md>).

### Foreign tables

Foreign tables represent data stored in external systems connected to Azure Databricks through Lakehouse Federation. Foreign tables are read-only on Azure Databricks. See [Foreign tables](<foreign.md>).

### Temporary tables

Temporary tables are session-scoped tables that store data for the duration of a Azure Databricks session. They're useful for materializing intermediate results without creating permanent tables in your catalog. Azure Databricks automatically drops temporary tables when the session ends, and you don't need catalog or schema privileges to create them. See [Temporary tables in Databricks SQL and Databricks Runtime](<temporary_tables/_index.md>).

## Select a table type

Use *managed tables* for most new tables. Azure Databricks automates optimization, storage lifecycle management, and external access.

Use *external tables* when:

- You need to register existing data in cloud storage without moving it.
- You require direct path-based access from non-Azure Databricks clients.
- You're working with file formats not supported by managed tables, such as CSV or JSON.
- Dropping the table should not delete the underlying data files.

Use *foreign tables* when you need read-only access to data in an external system connected through Lakehouse Federation, such as a Hive metastore or AWS Glue catalog.

For storage format, Delta Lake is the default and recommended for most workloads. Use Apache Iceberg when integrating with external systems that require the Iceberg format.

## Tables in Unity Catalog

In Unity Catalog, tables exist in the third level of the three-level namespace (`catalog.schema.table`), as shown in the following diagram:

![Unity Catalog object model diagram, focused on table](<../_media/object_model_table_e98939_5d823f.png>)

## Basic table permissions

Most table operations require `USE CATALOG` and `USE SCHEMA` permissions on the catalog and schema containing a table.

The following table summarizes the additional permissions needed for common table operations in Unity Catalog:

| Operation | Permissions |
| --- | --- |
| Create a table | `CREATE TABLE` on the containing schema |
| Query a table | `SELECT` on the table |
| Update, delete, merge, or insert data to a table | `SELECT` and `MODIFY` on the table. Alternatively, grant finer-grained write access with the `INSERT`, `UPDATE`, and `DELETE` privileges ([Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)). See [Fine-grained DML privileges](<../27_Unity_Catalog/fine_grained_dml_privileges.md>). |
| Drop a table | `MANAGE` on the table |
| Replace a table | `MANAGE` on the table, `CREATE TABLE` on the containing schema |

For SQL syntax reference for these operations, see:

- [CREATE TABLE [USING]](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using)
- [ALTER TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table)
- [DROP TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table)
- [SHOW TABLES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-tables)

For more information about Unity Catalog permissions, see [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).
