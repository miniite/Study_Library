---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/07_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - APPLY TAG

[← Detailed Unity Catalog privileges reference - ALL PRIVILEGES](<06_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - BROWSE →](<08_Detailed_Unity_Catalog_privileges.md>) · section 7/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL METADATA`, `FUNCTION` (registered models only), `MATERIALIZED VIEW`, `SECRET`, `SERVICE`, `TABLE`, `VIEW`, `VOLUME`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to add and edit tags on a securable object. In addition:

- For a [table](<../securable_objects/05_Table.md#table>) or [view](<../securable_objects/06_View.md#view>), having `APPLY TAG` also enables column-level tagging.
- For a registered [model](<../securable_objects/08_Function.md#model>), `APPLY TAG` also enables version-level tagging.

The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema. [External metadata](<../securable_objects/13_External_location.md#external-metadata>) objects are not contained in a catalog or schema, so these usage privileges do not apply.

To apply a [governed tag](<../governed_tags/_index.md>), you must also have the `ASSIGN` privilege on the governed tag. See [Manage permissions on governed tags](<../manage_permissions.md>).

Important

Applying tags to [external metadata](<../securable_objects/13_External_location.md#external-metadata>) objects is in Public Preview. SQL support for tagging external metadata requires Databricks Runtime 18.2 or above.
