---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/09_SQL_warehouse_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - SQL warehouse ACLs

[← MLflow model ACLs](<08_MLflow_model_ACLs.md>) · [overview ↑](<_index.md>) · section 9/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a SQL warehouse, you must be a workspace admin or have unrestricted cluster creation permissions. For details, see [Create a SQL warehouse](<../../18_Compute/create/_index.md>). The following table covers permissions on existing warehouses.

| Ability | NO PERMISSIONS | CAN VIEW | CAN MONITOR | CAN USE | IS OWNER | CAN MANAGE |
| --- | --- | --- | --- | --- | --- | --- |
| Start the warehouse |  |  | ✓ | ✓ | ✓ | ✓ |
| View warehouse details |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| View warehouse queries |  | ✓ | ✓ |  | ✓ | ✓ |
| Run queries |  |  | ✓ | ✓ | ✓ | ✓ |
| View warehouse monitoring tab |  | ✓ | ✓ |  | ✓ | ✓ |
| Stop the warehouse |  |  |  |  | ✓ | ✓ |
| Delete the warehouse |  |  |  |  | ✓ | ✓ |
| Edit the warehouse |  |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ | ✓ |

## AI Search endpoint ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| Get endpoint |  | ✓ | ✓ | ✓ |
| List endpoints |  | ✓ | ✓ | ✓ |
| Create endpoint |  | ✓ | ✓ | ✓ |
| Use endpoint (create index) |  |  | ✓ | ✓ |
| Delete endpoint |  |  |  | ✓ |
| Modify permissions |  |  |  | ✓ |
