---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/10_Secret"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Secret

[← Service](<09_Service.md>) · [Feature →](<11_Feature.md>) · section 10/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **secret** is a securable object that stores a sensitive value, such as a credential or an API token. Secrets let you govern access to sensitive values in Unity Catalog and reference them in code or from other Unity Catalog objects without exposing the value. Secrets are part of the three-level namespace (`catalog.schema.secret`).

The following table summarizes important details about secrets:

| Detail | Description |
| --- | --- |
| Usage privileges | To use a secret, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to the relevant secret-level privilege. |
| Secret privileges | `CREATE SECRET` allows a user to create secrets in a schema. `READ SECRET` allows a user to retrieve a secret value. `WRITE SECRET` allows a user to update a secret value. `REFERENCE SECRET` allows a Unity Catalog object to reference a secret without exposing its value to the user. `APPLY TAG` allows a user to add and edit tags on a secret. |
| Inheritance | Secret privileges granted at the catalog or schema level apply to all current and future secrets in that catalog or schema. See [Privilege inheritance](<../permissions_concepts/_index.md>). |

For more information about secrets in Unity Catalog, see [Secrets in Unity Catalog](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).
