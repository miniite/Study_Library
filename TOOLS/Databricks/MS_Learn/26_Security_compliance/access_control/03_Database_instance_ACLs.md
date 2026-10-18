---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/03_Database_instance_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Database instance ACLs

[← Compute ACLs](<02_Compute_ACLs.md>) · [Lakebase project ACLs →](<04_Lakebase_project_ACLs.md>) · section 3/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| Get database instance |  | ✓ | ✓ | ✓ |
| List database instances |  | ✓ | ✓ | ✓ |
| Create database instance |  | ✓ | ✓ | ✓ |
| Create synced table |  |  | ✓ | ✓ |
| Create Unity Catalog database catalog |  |  |  | ✓ |
| Modify Postgres roles |  |  |  | ✓ |
| Delete database instance |  |  |  | ✓ |
| Modify permissions |  |  |  | ✓ |
| Pause database instance |  |  |  | ✓ |
| Resume database instance |  |  |  | ✓ |

Note

- All workspace users automatically inherit CAN CREATE permission. This permission cannot be assigned or removed.
- When performing operations that interact with Unity Catalog you need to have permissions on the Unity Catalog object:
  - Create Unity Catalog database catalog: Requires the `CREATE CATALOG` privilege on the Unity Catalog metastore.
  - Create synced table: Requires Unity Catalog permissions to read the source table, write to the destination schema, and write to the pipeline storage schema.
