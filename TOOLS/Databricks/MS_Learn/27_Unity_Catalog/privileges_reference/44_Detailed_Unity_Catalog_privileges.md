---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/44_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - READ METADATA

[← Detailed Unity Catalog privileges reference - READ FILES](<43_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - READ SECRET →](<45_Detailed_Unity_Catalog_privileges.md>) · section 44/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 44/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `CLEAN ROOM`, `CONNECTION`, `EXTERNAL LOCATION`, `EXTERNAL METADATA`, `FEATURE`, `FUNCTION` (including models), `MATERIALIZED VIEW`, `SERVICE`, `SERVICE CREDENTIAL`, `STORAGE CREDENTIAL`, `TABLE`, `VIEW`, `VOLUME`**
- **Applicable container objects: Unity Catalog metastore, `SCHEMA`, `CATALOG`**

Allows a user to view all of an object's metadata without granting the ability to modify the object or read its data. `READ METADATA` provides read-only visibility into the same metadata available to the object's owner or a user with `MANAGE`, including security-sensitive information that `BROWSE` doesn't expose. This includes, but is not limited to:

- Privilege grants
- [Row filters and column masks](<../filters_and_masks/_index.md>)
- [Attribute-based access control (ABAC) policies](<../abac.md>)
- [View](<../securable_objects/06_View.md#view>) and [function](<../securable_objects/08_Function.md#function>) definitions
- Credential details, such as storage credential names and IDs

`READ METADATA` is intended for users who inspect and debug access controls, such as security auditors, data governance teams, and site reliability engineers (SREs). Because `READ METADATA` exposes sensitive metadata, Databricks recommends granting this privilege only to trusted principals. To let users discover objects and view basic metadata without exposing this sensitive information, grant `BROWSE` instead. See [BROWSE](#browse).

`READ METADATA` is a [child privilege](<../permissions_concepts/_index.md>) of `MANAGE`. Like `MANAGE`, it is not included in `ALL PRIVILEGES` and must be granted explicitly. See [MANAGE](#manage).

To exercise `READ METADATA`, the user must also have the required usage privileges on the object's parent containers. `READ METADATA` doesn't require a usage privilege on the same level that it's granted. No usage privileges are required when `READ METADATA` is granted on the [metastore](<../securable_objects/02_Metastore.md#metastore>) or on a [catalog](<../securable_objects/03_Catalog.md#catalog>). See [Usage privilege requirements for `MANAGE`](<../permissions_concepts/_index.md>).

Due to [privilege inheritance](<../permissions_concepts/_index.md>), granting `READ METADATA` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) or [schema](<../securable_objects/04_Schema.md#schema>) automatically grants it on all current and future objects they contain. Unlike other metastore-level privileges, `READ METADATA` granted on the [metastore](<../securable_objects/02_Metastore.md#metastore>) also inherits down to all objects in the metastore.
