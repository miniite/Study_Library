---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/37_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - MANAGE

[← Detailed Unity Catalog privileges reference - INSERT](<36_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - MANAGE ACCESS CONTROL →](<38_Detailed_Unity_Catalog_privileges.md>) · section 37/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 37/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `CLEAN ROOM`, `CONNECTION`, `EXTERNAL LOCATION`, `EXTERNAL METADATA`, `FEATURE`, `FUNCTION` (including models), `MATERIALIZED VIEW`, `SERVICE CREDENTIAL`, `STORAGE CREDENTIAL`, `TABLE`, `VIEW`, `VOLUME`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to manage privileges on, transfer ownership of, and delete an object without being the owner. `MANAGE` is similar to object ownership, but there are some important differences. See [Ownership versus the `MANAGE` privilege](<../permissions_concepts/_index.md>).

Users with `MANAGE` are not automatically granted all privileges on the object. They must be granted each specific privilege separately, but users with `MANAGE` can explicitly grant themselves these privileges.

To exercise `MANAGE`, the user must also have the required usage privileges on the object's parent containers. `MANAGE` doesn't require a usage privilege on the same level that it's granted. See [Usage privilege requirements for `MANAGE`](<../permissions_concepts/_index.md>).

If `MANAGE` is granted on a container object, the user also gets `MANAGE` on all child objects. For example, granting `MANAGE` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) also explicitly grants `MANAGE` on all child schemas and tables.

`ALL PRIVILEGES` does not include the `MANAGE` privilege.
