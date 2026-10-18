---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/02_What_privileges_apply_to_each_secu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - What privileges apply to each securable object?

[← Securable objects in Unity Catalog](<01_Securable_objects_in_Unity_Catalog.md>) · [Overview of privileges in Unity Catalog →](<03_Overview_of_privileges_in_Unity_Ca.md>) · section 2/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the privileges that apply to each securable object in Unity Catalog. To learn how to grant privileges in Unity Catalog, see [Show, grant, and revoke privileges](<../manage_privileges/_index.md>).

| Securable | Privileges |
| --- | --- |
| [Metastore](<../securable_objects/02_Metastore.md#metastore>) | `CREATE CATALOG`, `CREATE CLEAN ROOM`, `CREATE CONNECTION`, `CREATE EXTERNAL LOCATION`, `CREATE EXTERNAL METADATA`, `CREATE PROVIDER`, `CREATE RECIPIENT`, `CREATE SHARE`,`CREATE SERVICE CREDENTIAL`, `CREATE STORAGE CREDENTIAL`, `MANAGE ALLOWLIST`, `READ METADATA`, `SET SHARE PERMISSION`, `USE MARKETPLACE ASSETS`, `USE PROVIDER`, `USE RECIPIENT`, `USE SHARE` When granted on the [metastore](<../securable_objects/02_Metastore.md#metastore>), `READ METADATA` inherits down to all objects in the metastore. This is unlike other metastore-level privileges, which don't follow privilege inheritance. |
| [Catalog](<../securable_objects/03_Catalog.md#catalog>) | `ALL PRIVILEGES`, `APPLY TAG`, `BROWSE`, `CREATE SCHEMA`, `USE CATALOG` All users have `USE CATALOG` on the `main` catalog by default. The following privileges apply to securable objects in a catalog. You can grant these privileges at the catalog level to apply them to current and future objects in the catalog. `CREATE FEATURE`, `CREATE FUNCTION`, `CREATE SECRET`, `CREATE TABLE`, `CREATE MATERIALIZED VIEW`, `CREATE MODEL`, `CREATE SERVICE`, `CREATE VOLUME`, `DELETE`, `EXTERNAL USE SCHEMA`, `INSERT`, `READ FEATURE`, `READ METADATA`, `READ SECRET`, `READ VOLUME`, `REFERENCE SECRET`, `REFRESH`, `UPDATE`, `WRITE SECRET`, `WRITE VOLUME`, `EXECUTE`, `MANAGE`, `MODIFY`, `SELECT`, `USE SCHEMA` |
| [Schema](<../securable_objects/04_Schema.md#schema>) | `ALL PRIVILEGES`, `APPLY TAG`, `CREATE FEATURE`, `CREATE FUNCTION`, `CREATE SECRET`, `CREATE TABLE`, `CREATE MODEL`, `CREATE SERVICE`, `CREATE VOLUME`, `CREATE MATERIALIZED VIEW`, `MANAGE`, `READ METADATA`, `EXTERNAL USE SCHEMA`, `USE SCHEMA` The following privileges apply to securable objects within a schema. You can grant these privileges at the schema level to apply them to current and future objects within the schema. `DELETE`, `EXECUTE`, `INSERT`, `MODIFY`, `READ FEATURE`, `READ SECRET`, `READ VOLUME`, `REFERENCE SECRET`, `REFRESH`, `SELECT`, `UPDATE`, `WRITE SECRET`, `WRITE VOLUME` |
| [Table](<../securable_objects/05_Table.md#table>) | `ALL PRIVILEGES`, `APPLY TAG`, `DELETE`, `INSERT`, `MANAGE`, `MODIFY`, `READ METADATA`, `SELECT`, `UPDATE` `INSERT`, `UPDATE`, and `DELETE` are currently in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Fine-grained DML privileges](<../fine_grained_dml_privileges.md>). |
| [Materialized view](<../securable_objects/06_View.md#materialized-view>) | `ALL PRIVILEGES`, `APPLY TAG`, `MANAGE`, `READ METADATA`, `REFRESH`, `SELECT` |
| [View](<../securable_objects/06_View.md#view>) | `ALL PRIVILEGES`, `APPLY TAG`, `MANAGE`, `READ METADATA`, `SELECT` |
| [Volume](<../securable_objects/07_Volume.md#volume>) | `ALL PRIVILEGES`, `APPLY TAG`, `MANAGE`, `READ METADATA`, `READ VOLUME`, `WRITE VOLUME` |
| [Secret](<../securable_objects/10_Secret.md#secret>) | `ALL PRIVILEGES`, `APPLY TAG`, `MANAGE`, `READ METADATA`, `READ SECRET`, `REFERENCE SECRET`, `WRITE SECRET` `CREATE SECRET` is granted at the catalog or schema level. `BROWSE` does not apply to secrets. |
| [Feature](<../securable_objects/11_Feature.md#feature>) | `ALL PRIVILEGES`, `MANAGE`, `READ FEATURE`, `READ METADATA` |
| [External location](<../securable_objects/13_External_location.md#external-location>) | `ALL PRIVILEGES`, `BROWSE`, `CREATE EXTERNAL TABLE`, `CREATE EXTERNAL VOLUME`, `CREATE FOREIGN SECURABLE`, `CREATE MANAGED STORAGE`, `EXTERNAL USE LOCATION`, `MANAGE`, `READ FILES`, `READ METADATA`, `WRITE FILES` |
| [External metadata](<../securable_objects/13_External_location.md#external-metadata>) | `ALL PRIVILEGES`, `APPLY TAG`, `BROWSE`, `MANAGE`, `MODIFY`, `READ METADATA` |
| [Service credential](<../securable_objects/14_Service_credential.md#service-credential>) | `ALL PRIVILEGES`, `ACCESS`, `CREATE CONNECTION`, `MANAGE`, `READ METADATA` |
| [Storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>) | `ALL PRIVILEGES`, `CREATE EXTERNAL LOCATION`, `CREATE EXTERNAL TABLE`, `MANAGE`, `READ FILES`, `READ METADATA`, `WRITE FILES` |
| [Connection](<../securable_objects/15_Connection.md#connection>) | `ALL PRIVILEGES`, `CREATE FOREIGN CATALOG`, `MANAGE`, `READ METADATA`, `USE CONNECTION` |
| [Function](<../securable_objects/08_Function.md#function>) | `ALL PRIVILEGES`, `APPLY TAG` (models only), `CREATE MODEL VERSION` (models only), `EXECUTE`, `MANAGE`, `READ METADATA` |
| [Model](<../securable_objects/08_Function.md#model>) | Registered models are a type of [function](<../securable_objects/08_Function.md#function>). |
| [Service](<../securable_objects/09_Service.md#service>) | `ALL PRIVILEGES`, `APPLY TAG`, `EXECUTE`, `MANAGE`, `READ METADATA` |
| [Share](<../securable_objects/15_Connection.md#share>) | `SELECT` (Can be granted to `RECIPIENT`) |
| [Recipient](<../securable_objects/15_Connection.md#recipient>) | None |
| [Provider](<../securable_objects/15_Connection.md#provider>) | None |
| [Clean room](<../securable_objects/15_Connection.md#clean-room>) | `ALL PRIVILEGES`, `BROWSE`, `EXECUTE CLEAN ROOM TASK`, `MANAGE`, `MODIFY CLEAN ROOM`, `READ METADATA` |
