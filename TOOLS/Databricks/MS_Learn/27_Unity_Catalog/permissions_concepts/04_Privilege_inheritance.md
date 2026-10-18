---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/permissions_concepts/04_Privilege_inheritance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog permissions model concepts - Privilege inheritance

[← Ownership](<03_Ownership.md>) · [overview ↑](<_index.md>) · section 4/4 of [Unity Catalog permissions model concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how the Unity Catalog permissions model works, including the object hierarchy, privileges, ownership, usage privileges, and inheritance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

If you created your Unity Catalog metastore during the public preview (before August 25, 2022), you might be on an earlier privilege model that doesn't support the current inheritance model. You can upgrade to Privilege Model version 1.0 to get privilege inheritance. See [Upgrade to privilege inheritance](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model).

Privilege inheritance is a key feature of the Unity Catalog permissions model. When you grant a privilege on a parent object, that privilege automatically applies to all current and future child objects. This simplifies access management by reducing the number of individual grants you need to make.

Privileges inherit downward through the object model hierarchy:

- A privilege granted on a catalog applies to all schemas in that catalog, and all tables, views, volumes, and functions in those schemas
- A privilege granted on a schema applies to all tables, views, volumes, and functions in that schema

For example, if you grant a user the `SELECT` privilege on a catalog, then that user can read all tables and views in that catalog (with the appropriate `USE CATALOG` and `USE SCHEMA` usage privileges).

Denials inherit downward the same way. When you deny a privilege on a parent object, that privilege is automatically denied on all current and future child objects.

These inheritance rules apply whether you assign a privilege manually with `GRANT` or use [attribute-based access control (ABAC)](<../abac.md>) policies to grant or deny it.

Important

Privileges granted on a metastore do not inherit to child objects. Metastore-level grants control metastore-scoped operations like `CREATE CATALOG` and `CREATE EXTERNAL LOCATION`, not access to data within the metastore.

The `READ METADATA` privilege is an exception. When granted on a metastore, `READ METADATA` inherits down to all objects in the metastore, and no usage privileges (`USE CATALOG` or `USE SCHEMA`) are required to exercise it. See [READ METADATA](<../privileges_reference/_index.md>).

Ownership doesn't inherit downward in Unity Catalog. As the owner of an object, you're automatically granted all privileges on that object only. You don't automatically assume ownership of child objects created under your object. However, you do automatically get the `MANAGE` privilege on all new and existing child objects.

### Inheritance examples

Suppose you grant `SELECT`, `USE CATALOG`, and `USE SCHEMA` at the catalog level to the `finance_team` group:

```sql
GRANT USE CATALOG, USE SCHEMA, SELECT ON CATALOG sales TO finance_team;
```

This grant allows the `finance_team` group to:

- Access the `sales` catalog
- Access all schemas in the catalog
- Read data from all current and future tables and views in the catalog

Suppose you grant `CREATE TABLE`, `USE CATALOG`, and `USE SCHEMA` at the catalog level to the `data_engineers` group:

```sql
GRANT USE CATALOG, USE SCHEMA, CREATE TABLE ON CATALOG analytics TO data_engineers;
```

This grant allows the `data_engineers` group to:

- Access the `analytics` catalog
- Access all schemas in the catalog
- Create tables in any current or future schema in the catalog

For instructions on how to grant and revoke privileges, see [Show, grant, and revoke privileges](<../manage_privileges/_index.md>).
