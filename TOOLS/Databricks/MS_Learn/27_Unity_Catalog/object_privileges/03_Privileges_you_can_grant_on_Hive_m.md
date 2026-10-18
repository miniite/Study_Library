---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_privileges/03_Privileges_you_can_grant_on_Hive_m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore privileges and securable objects (legacy) - Privileges you can grant on Hive metastore objects

[← Securable objects in the Hive metastore](<02_Securable_objects_in_the_Hive_meta.md>) · [Dynamic view functions →](<04_Dynamic_view_functions.md>) · section 3/4 of [Hive metastore privileges and securable objects (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to set privileges on tables, schemas, views, functions, and subsets of these in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- `SELECT`: gives read access to an object.
- `CREATE`: gives ability to create an object (for example, a table in a schema).
- `MODIFY`: gives ability to add, delete, and modify data to or from an object.
- `USAGE`: does not give any abilities, but is an additional requirement to perform any action on a schema object.
- `READ_METADATA`: gives ability to view an object and its metadata.
- `CREATE_NAMED_FUNCTION`: gives ability to create a named UDF in an existing catalog or schema.
- `MODIFY_CLASSPATH`: gives ability to add files to the Spark class path.
- `ALL PRIVILEGES`: gives all privileges (is translated into all the above privileges).

Note

The `MODIFY_CLASSPATH` privilege is not supported in Databricks SQL.

### `USAGE` privilege

To perform an action on a schema object in the Hive metastore, a user must have the `USAGE` privilege on that schema in addition to the privilege to perform that action. Any one of the following satisfies the `USAGE` requirement:

- Be a workspace admin
- Have the `USAGE` privilege on the schema or be in a group that has the `USAGE` privilege on the schema
- Have the `USAGE` privilege on the `CATALOG` or be in a group that has the `USAGE` privilege
- Be the owner of the schema or be in a group that owns the schema

Even the owner of an object inside a schema must have the `USAGE` privilege in order to use it.

## Privilege hierarchy

When table access control is enabled on the workspace and on all clusters, SQL objects in Azure Databricks are hierarchical and privileges are inherited downward. This means that granting or denying a privilege on the `CATALOG` automatically grants or denies the privilege to all schemas in the catalog. Similarly, privileges granted on a schema object are inherited by all objects in that schema. This pattern is true for all securable objects.

If you deny a user privileges on a table, the user can't see the table by attempting to list all tables in the schema. If you deny a user privileges on a schema, the user can't see that the schema exists by attempting to list all schemas in the catalog.
