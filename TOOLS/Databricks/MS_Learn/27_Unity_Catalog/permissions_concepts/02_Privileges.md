---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/permissions_concepts/02_Privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog permissions model concepts - Privileges

[← Securable objects](<01_Securable_objects.md>) · [Ownership →](<03_Ownership.md>) · section 2/4 of [Unity Catalog permissions model concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how the Unity Catalog permissions model works, including the object hierarchy, privileges, ownership, usage privileges, and inheritance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Privileges determine what actions a user or group can perform on a securable object. Common privileges include:

- `SELECT`: Read data from tables or views
- `MODIFY`: Write data to tables or views
- `USE CATALOG`: Access a catalog (requires additional privileges to work with child objects)
- `USE SCHEMA`: Access a schema (requires additional privileges to work with child objects)
- `CREATE TABLE`: Create tables within a schema

A user or group must be explicitly granted a privilege to perform an action.

The following sections describe important special privileges in Azure Databricks. For a complete reference of all privileges, see [Unity Catalog privileges reference](<../privileges_reference/_index.md>).

### Usage privileges

`USE CATALOG` and `USE SCHEMA` are usage privileges. Generally, usage privileges are a prerequisite to interact with an object and its child objects in the hierarchy.

To work with any object in a catalog, you need the `USE CATALOG` privilege on the catalog, and to work with any object in a schema, you need the `USE SCHEMA` privilege on the schema. Managing an object with the `MANAGE` privilege is an exception, with reduced usage privilege requirements. See [Usage privilege requirements for `MANAGE`](#manage-usage-requirements).

For example, to perform most operations on tables, views, volumes, or functions, you need:

1. `USE CATALOG` on the parent catalog
2. `USE SCHEMA` on the parent schema
3. The specific privilege for the operation (such as `SELECT`, `MODIFY`, or `EXECUTE`)

All three are required. Having only the `SELECT` privilege on a table is not sufficient to read it if you lack `USE CATALOG` or `USE SCHEMA` on its parent objects.

Usage privileges provide an important access control mechanism for higher-level administrators. For example, even if a table owner wants to share their table with other users, those users cannot access the table without `USE CATALOG` and `USE SCHEMA` privileges on the parent objects. Because only catalog and schema owners or users with the `MANAGE` privilege can grant these usage privileges, this prevents table owners from granting access outside approved boundaries.

#### Usage privilege requirements for `MANAGE`

The `MANAGE` privilege has reduced usage privilege requirements. To exercise `MANAGE`, you don't need a usage privilege at the level where `MANAGE` is granted: `MANAGE` on a catalog doesn't require `USE CATALOG` on that catalog, and `MANAGE` on a schema doesn't require `USE SCHEMA` on that schema. You need the usage privilege only on the container levels strictly *above* the level where you hold `MANAGE`, not at or below that level. On each of those higher levels, you can satisfy the requirement with `USE CATALOG` or `USE SCHEMA`, or with ownership or `MANAGE`. Because `MANAGE` on a container is inherited by all of its child objects, holding `MANAGE` at a higher level means you need no usage privileges below it. For example:

- `MANAGE` on a catalog requires no usage privileges. You can manage the catalog and any schema, table, or other object within it without `USE CATALOG` or `USE SCHEMA`.
- `MANAGE` on a schema requires `USE CATALOG` on the parent catalog (or ownership or `MANAGE` on that catalog), but not `USE SCHEMA` on the schema.
- `MANAGE` on a non-container object, such as a table, view, volume, or function, requires `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema (or ownership or `MANAGE` on either parent).

This reduction applies only to the metadata capabilities that `MANAGE`, and any child privileges of `MANAGE` such as `READ METADATA`, provide. Data-access privileges such as `SELECT` and `MODIFY` still require `USE CATALOG` and `USE SCHEMA`, even for users with `MANAGE`. For more information about what `MANAGE` allows, see [The `MANAGE` privilege](#manage-privilege).

The following table shows common operations and their required privileges:

| Operation | Required privileges |
| --- | --- |
| Read data from a table or view | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `SELECT` on table or view |
| Write data to a table | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `MODIFY` on table |
| Create a schema in a catalog | `USE CATALOG` on catalog, `CREATE SCHEMA` on catalog |
| Create a table in a schema | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `CREATE TABLE` on schema (or catalog if granted at catalog-level) |
| Execute a function | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `EXECUTE` on function |
| Read files from a volume | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `READ VOLUME` on volume |
| Manage a catalog (grant privileges, transfer ownership, drop) | `MANAGE` on catalog (no usage privileges required) |
| Manage a schema (grant privileges, transfer ownership, drop) | `USE CATALOG` on catalog, `MANAGE` on schema |
| Manage a table, view, volume, or function (grant privileges, transfer ownership, drop) | `USE CATALOG` on catalog, `USE SCHEMA` on schema, `MANAGE` on the object |

### `ALL PRIVILEGES` behavior

`ALL PRIVILEGES` *implies* all applicable privileges for a specific object type, without Azure Databricks explicitly granting each individual privilege. For example:

- `ALL PRIVILEGES` on a table implies the ability to perform `SELECT`, `MODIFY`, and `APPLY TAG`.
- `ALL PRIVILEGES` on a volume implies the ability to perform `READ VOLUME`, `WRITE VOLUME`, and `APPLY TAG`.
- `ALL PRIVILEGES` on a schema implies all schema-level privileges.
- `ALL PRIVILEGES` on a catalog implies all catalog-level privileges.

`ALL PRIVILEGES` does not include the `EXTERNAL USE SCHEMA`, `EXTERNAL USE LOCATION`, `MANAGE`, or `READ METADATA` privileges.

For more details on how `ALL PRIVILEGES` is evaluated and revoked, see [ALL PRIVILEGES](<../privileges_reference/_index.md>).

### The `MANAGE` privilege

The `MANAGE` privilege allows users to manage privileges on, transfer ownership of, and delete an object without being the owner. Having `MANAGE` is similar to ownership, but there are some important differences. See [Ownership versus the `MANAGE` privilege](#ownership-vs-manage).

To exercise `MANAGE`, users need the appropriate usage privileges on the parent containers above the object where `MANAGE` is granted, but not on that object itself. For example, `MANAGE` on a catalog requires no usage privileges at all. For full details, see [Usage privilege requirements for `MANAGE`](#manage-usage-requirements).

If `MANAGE` is granted on a container object, the user also gets `MANAGE` on all child objects.

For full details, see [MANAGE](<../privileges_reference/_index.md>).

### The `BROWSE` privilege

`BROWSE` allows users to discover objects and view their metadata without granting access to the underlying data. Users with `BROWSE` can see that an object exists, view its name, description, and tags, and request access to it without needing `USE CATALOG` or `USE SCHEMA`.

`BROWSE` is granted at the catalog level and applies to all objects within that catalog. Databricks recommends granting `BROWSE` on catalogs to the `All account users` group to make data discoverable throughout your organization.

For full details, see [BROWSE](<../privileges_reference/_index.md>).

### Composite and child privileges

Some privileges are related through a composite-child relationship. A *composite privilege* grants a broad set of capabilities, and each of its *child privileges* grants a subset of those capabilities. Child privileges let you delegate part of a composite privilege's access without granting the full privilege.

Composite and child privileges are granted and revoked independently. Granting a composite privilege does not grant its child privileges, and revoking a composite privilege does not revoke any child privilege that was granted explicitly.

The following are examples of composite and child privileges:

- `MANAGE` is a composite privilege, and `READ METADATA` and `MANAGE ACCESS CONTROL` are its children.
  - `READ METADATA` grants read-only visibility into an object's metadata, without the modification and management abilities that `MANAGE` includes. See [READ METADATA](<../privileges_reference/_index.md>).
  - `MANAGE ACCESS CONTROL` grants the access-management subset of `MANAGE`, such as managing privileges, ownership, and [attribute-based access control (ABAC)](<../abac.md>) policies. It can be denied through an [ABAC DENY policy](<../deny_policies/_index.md>), but not granted.
- `MODIFY` is a composite privilege, and `INSERT`, `UPDATE`, and `DELETE` ([Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)) are its children. Each grants a subset of the write access that `MODIFY` provides. See [Fine-grained DML privileges](<../fine_grained_dml_privileges.md>).
