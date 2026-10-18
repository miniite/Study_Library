---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore privileges and securable objects (legacy)

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set privileges on tables, schemas, views, functions, and subsets of these in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the privilege model for the legacy Azure Databricks Hive metastore, which is built in to each Azure Databricks workspace. It also describes how to grant, deny, and revoke privileges for objects in the built-in Hive metastore. Unity Catalog uses a different model for granting privileges. See [Unity Catalog privileges reference](<../privileges_reference/_index.md>).

Note

Table access control for data managed by the Hive metastore is a legacy data governance model. Databricks recommends that you [upgrade the tables managed by the Hive metastore to the Unity Catalog metastore](<../migrate/_index.md>). Unity Catalog simplifies security and governance of your data by providing a central place to administer and audit data access across multiple workspaces in your account. To learn more about how the legacy privilege model differs from the Unity Catalog privilege model, see [Work with the legacy Hive metastore alongside Unity Catalog](<../hive_metastore/_index.md>).

## Sections (read in order)

1. [Requirements + Manage privileges on objects in the Hive metastore](<01_Requirements_Manage_privileges_on.md>)
2. [Securable objects in the Hive metastore](<02_Securable_objects_in_the_Hive_meta.md>)
3. [Privileges you can grant on Hive metastore objects](<03_Privileges_you_can_grant_on_Hive_m.md>)
4. [Dynamic view functions](<04_Dynamic_view_functions.md>)
