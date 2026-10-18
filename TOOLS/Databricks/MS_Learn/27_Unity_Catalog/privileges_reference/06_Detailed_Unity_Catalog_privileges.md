---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/06_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - ALL PRIVILEGES

[← Detailed Unity Catalog privileges reference - ACCESS](<05_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - APPLY TAG →](<07_Detailed_Unity_Catalog_privileges.md>) · section 6/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `CONNECTION`, `EXTERNAL LOCATION`, `EXTERNAL METADATA`, `FEATURE`, `FUNCTION` (including models), `MATERIALIZED VIEW`, `SERVICE CREDENTIAL`, `STORAGE CREDENTIAL`, `TABLE`, `VIEW`, `VOLUME`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

`ALL PRIVILEGES` is a special privilege that allows a user to perform all capabilities on the securable object and its child objects. `ALL PRIVILEGES` *implies* all applicable privileges for a specific object type, and Azure Databricks doesn't explicitly grant each individual privilege.

The following table describes what `ALL PRIVILEGES` implies for data objects in the Unity Catalog hierarchy:

| Object type | Implied privileges |
| --- | --- |
| [Catalog](<../securable_objects/03_Catalog.md#catalog>) | Implies all catalog-level privileges\* |
| [Schema](<../securable_objects/04_Schema.md#schema>) | Implies all schema-level privileges\* |
| [Table](<../securable_objects/05_Table.md#table>) | Implies the ability to perform `SELECT`, `MODIFY`, and `APPLY TAG` |
| [View](<../securable_objects/06_View.md#view>) | Implies the ability to perform `SELECT` and `APPLY TAG` |
| [Materialized view](<../securable_objects/06_View.md#materialized-view>) | Implies the ability to perform `SELECT`, `REFRESH`, and `APPLY TAG` |
| [Volume](<../securable_objects/07_Volume.md#volume>) | Implies the ability to perform `READ VOLUME`, `WRITE VOLUME`, and `APPLY TAG` |
| [Function](<../securable_objects/08_Function.md#function>) (including models) | Implies the ability to perform `EXECUTE`. For registered models, also implies `APPLY TAG` and `CREATE MODEL VERSION` |
| [Feature](<../securable_objects/11_Feature.md#feature>) | Implies the ability to perform `READ FEATURE` |

The following table describes what `ALL PRIVILEGES` implies for non-data securable objects:

| Object type | Implied privileges |
| --- | --- |
| [Connection](<../securable_objects/15_Connection.md#connection>) | Implies the ability to perform `CREATE FOREIGN CATALOG` and `USE CONNECTION` |
| [External location](<../securable_objects/13_External_location.md#external-location>) | Implies the ability to perform `BROWSE`, `CREATE EXTERNAL TABLE`, `CREATE EXTERNAL VOLUME`, `CREATE FOREIGN SECURABLE`, `CREATE MANAGED STORAGE`, `READ FILES`, and `WRITE FILES`\* |
| [External metadata](<../securable_objects/13_External_location.md#external-metadata>) | Implies the ability to perform `APPLY TAG`, `BROWSE`, and `MODIFY` |
| [Service credential](<../securable_objects/14_Service_credential.md#service-credential>) | Implies the ability to perform `ACCESS` and `CREATE CONNECTION` |
| [Storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>) | Implies the ability to perform `CREATE EXTERNAL LOCATION`, `CREATE EXTERNAL TABLE`, `READ FILES`, and `WRITE FILES` |

\*To prevent accidental data exfiltration or privilege escalation, `ALL PRIVILEGES` does not include the `EXTERNAL USE SCHEMA`, `EXTERNAL USE LOCATION`, `MANAGE`, or `READ METADATA` privileges.

When listing permissions using the Databricks API or with a [`SHOW GRANTS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-show-grant) command for a user with `ALL PRIVILEGES`, only `ALL PRIVILEGES` is returned, not the individual implied privileges like `SELECT` or `MODIFY`.

When `ALL PRIVILEGES` is revoked, both the `ALL PRIVILEGES` grant and any individual privileges implied by it are removed. The `EXTERNAL USE SCHEMA`, `EXTERNAL USE LOCATION`, `MANAGE`, and `READ METADATA` privileges are not affected.

To maintain backward compatibility, `ALL PRIVILEGES` is evaluated at the time permissions checks are made. This means that as Azure Databricks releases new privileges and securable objects, an existing `ALL PRIVILEGES` grant automatically includes any new privileges applicable to the securable object, and all new and existing child objects.
