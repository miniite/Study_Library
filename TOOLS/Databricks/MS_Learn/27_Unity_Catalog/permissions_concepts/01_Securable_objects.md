---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/permissions_concepts/01_Securable_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog permissions model concepts - Securable objects

[← overview](<_index.md>) · [Privileges →](<02_Privileges.md>) · section 1/4 of [Unity Catalog permissions model concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how the Unity Catalog permissions model works, including the object hierarchy, privileges, ownership, usage privileges, and inheritance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, data and metadata live in a top-level container called a metastore. Within this metastore, data is represented as objects in a three-level namespace: `catalog`.`schema`.`table`. This hierarchical structure also provides the foundation for access control in Unity Catalog.

![Unity Catalog object model hierarchy](<../../_media/object_hierarchy_446fae_e5164d.png>)

Every object in this hierarchy is a **securable object**. Access control in Unity Catalog works by granting privileges, such as `SELECT`, `MODIFY`, or `USE SCHEMA`, on these securable objects. This model provides fine-grained control over who can access and manage data across your organization.

For a complete list of securable objects and the privileges that apply to each, see [Unity Catalog privileges reference](<../privileges_reference/_index.md>).

### Container objects

Some securable objects in Unity Catalog are **container objects**, meaning they contain child objects within the hierarchy. Container objects have a special role in the permissions model because privileges granted on them can affect their children through inheritance.

The following are container objects in Unity Catalog:

- Catalogs: The top level of the three-level namespace. Catalogs contain schemas as direct children.
- Schemas: The middle level of the three-level namespace. Schemas contain tables, views, volumes, and functions as direct children.

Container objects have several important characteristics:

| Characteristic | Description |
| --- | --- |
| Privilege inheritance | When you grant a privilege on a container object, that privilege automatically applies to all current and future child objects. For example, granting `SELECT` on a catalog allows users to read all tables in that catalog (with appropriate usage privileges). See [Privilege inheritance](#inheritance). |
| Usage privileges | Access to child objects requires the appropriate `USE CATALOG` or `USE SCHEMA` privilege on the parent container objects. See [Usage privileges](#usage-privileges). |
| Ability to manage child objects | When you own a container object, you automatically get the ability to manage all child objects, even if you don't own those children directly. See [Ownership](#ownership). |
| Creation privileges | Container objects support privileges that allow users to create child objects within them, such as `CREATE SCHEMA` on catalogs and `CREATE TABLE` on schemas. |

Non-container objects, like tables, views, volumes, and functions, don't contain child objects.
