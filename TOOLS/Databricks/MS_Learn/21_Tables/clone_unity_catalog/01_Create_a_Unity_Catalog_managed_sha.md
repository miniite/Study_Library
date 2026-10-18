---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_unity_catalog/01_Create_a_Unity_Catalog_managed_sha"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shallow clone for Unity Catalog tables - Create a Unity Catalog managed shallow clone

[← overview](<_index.md>) · [Use `VACUUM` with Unity Catalog shallow clones →](<02_Use_VACUUM_with_Unity_Catalog_shal.md>) · section 1/4 of [Shallow clone for Unity Catalog tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Shallow clone for Unity Catalog creates Delta Lake tables with independent access control without copying data files. Supported for managed tables in Databricks Runtime 13.3 LTS and above, and external tables in Databricks Runtime 14.3 LTS and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a shallow clone of a managed table in Unity Catalog.

```sql
CREATE TABLE <catalog-name>.<schema-name>.<target-table-name>
SHALLOW CLONE <catalog-name>.<schema-name>.<source-table-name>
```

To create a managed shallow clone on Unity Catalog, you must have the following privileges on the source and target resources.

| Resource | Permissions required |
| --- | --- |
| Source schema | `USE SCHEMA` |
| Source catalog | `USE CATALOG` |
| Target schema | `USE SCHEMA`, `CREATE TABLE` |
| Target catalog | `USE CATALOG` |

Like other create table statements, when you run `SHALLOW CLONE`, you own the target table. The owner of a cloned target table controls the access rights for that table independently of the source table. The owner of a cloned table might be different from the owner of a source table.

## Create a Unity Catalog external shallow clone

Create a Unity Catalog external shallow clone by specifying an external location.

```sql
CREATE TABLE <catalog-name>.<schema-name>.<target-table-name>
SHALLOW CLONE <catalog-name>.<schema-name>.<source-table-name>
LOCATION 's3://<bucket-name>/<path-name>/<target-table-name>'
```

To create an external shallow clone on Unity Catalog, you must have the following privileges on the source and target resources.

| Resource | Permissions required |
| --- | --- |
| Source schema | `USE SCHEMA` |
| Source catalog | `USE CATALOG` |
| Target schema | `USE SCHEMA`, `CREATE TABLE` |
| Target catalog | `USE CATALOG` |
| Target external location | `CREATE EXTERNAL TABLE` |

## Work with shallow cloned tables in standard access mode

To query a shallow clone in standard access mode (formerly shared access mode), you must have the following privileges on the table and containing resources:

| Resource | Permissions required |
| --- | --- |
| Catalog | `USE CATALOG` |
| Schema | `USE SCHEMA` |
| Table | `SELECT` |

You must also have `MODIFY` permissions on the target of the clone operation to run the following operations:

- `INSERT`
- `DELETE`
- `UPDATE`
- `MERGE`
- `CREATE TABLE`
- `DROP TABLE`

## Work with shallow cloned tables in dedicated access mode

When working with Unity Catalog shallow clones in dedicated access mode (formerly single user access mode), you must have permissions on the resources for both the cloned table source and the target table.

For simple queries, in addition to the required permissions on the target table, you must have `USE` permissions on the source catalog and schema and `SELECT` permissions on the source table. For any queries that update or insert records to the target table, you must also have `MODIFY` permissions on the source table.

Databricks recommends using Unity Catalog clones on compute with standard access mode as this allows independent changes of permissions for Unity Catalog shallow clone targets and their source tables.
