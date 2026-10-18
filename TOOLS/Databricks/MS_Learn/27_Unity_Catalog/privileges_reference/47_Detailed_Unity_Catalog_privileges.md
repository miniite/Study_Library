---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/47_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - REFERENCE SECRET

[← Detailed Unity Catalog privileges reference - READ VOLUME](<46_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - REFRESH →](<48_Detailed_Unity_Catalog_privileges.md>) · section 47/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 47/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `SECRET`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a Unity Catalog object to reference a secret by name so that the object can use the secret value at runtime without exposing it to the user. The user must also have `USE SCHEMA` on the parent schema and `USE CATALOG` on the parent catalog.

Depending on the object, referencing a secret requires either `REFERENCE SECRET` or `READ SECRET`. For example, creating or updating a [connection](<../securable_objects/15_Connection.md#connection>) that references a secret requires `READ SECRET`.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `REFERENCE SECRET` on a [schema](<../securable_objects/04_Schema.md#schema>) or [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant it on all current and future secrets in the schema or catalog. For more information about secrets, see [Secrets in Unity Catalog](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).
