---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/04_Schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Schema

[← Catalog](<03_Catalog.md>) · [Table →](<05_Table.md>) · section 4/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [catalog](#catalog), a **schema** (also called a database) is the second layer of the object hierarchy for your data assets. Schemas are [container objects](<../permissions_concepts/01_Securable_objects.md#container-objects>). A schema contains tables, views, volumes, and functions.

We frequently refer to the *three-level namespace* (that is, `catalog`.`schema`.`table`) for data in Unity Catalog. Here, the schema is the second layer of the three-level namespace.

The following table summarizes important details about schemas:

| Detail | Description |
| --- | --- |
| Inheritance | Privileges granted on a schema automatically apply to all current and future tables, views, volumes, and functions within it. For example, granting `SELECT` on a schema allows a user to read any table in that schema (with the appropriate `USE CATALOG` and `USE SCHEMA` [usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)). See [Privilege inheritance](<../permissions_concepts/_index.md>). Due to inheritance, schema-level privileges can be broad. Review what objects are contained in the schema before granting privileges to users. |
| Usage privilege (`USE SCHEMA`) | The `USE SCHEMA` [usage privilege](<../permissions_concepts/02_Privileges.md#usage-privileges>) is required before a user can interact with any object in a schema. This is in addition to `USE CATALOG` on the schema's parent catalog. A `USE SCHEMA` grant does not by itself provide access to data in the schema. |

For more information about schemas, see [Schemas](<../../06_Data_guides/schemas.md>).
