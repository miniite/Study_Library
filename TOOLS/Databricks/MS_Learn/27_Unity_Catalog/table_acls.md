---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/table_acls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore table access control (legacy)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use table access control to grant and deny access to your data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Azure Databricks workspace deploys with a built-in Hive metastore as a managed service. An instance of the metastore deploys to each cluster and securely accesses metadata from a central per-workspace repository.

By default, a cluster allows all users to access all data managed by the workspace's built-in Hive metastore unless table access control is enabled for that cluster. Table access control lets you programmatically grant and revoke access to objects in your workspace's Hive metastore from Python and SQL. When table access control is enabled, users can set permissions for data objects that are accessed using that cluster.

Note

Hive metastore table access control is a legacy data governance model. Databricks recommends that you [upgrade the tables managed by the Hive metastore to the Unity Catalog metastore](<migrate/_index.md>). Unity Catalog simplifies security and governance of your data by providing a central place to administer and audit data access across multiple workspaces in your account.

## Requirements

- This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- This feature requires a Data Science & Engineering cluster with an [appropriate configuration](<table_acl.md#table-access-control>) or a SQL warehouse.

This section covers:

- [Enable Hive metastore table access control on a cluster (legacy)](<table_acl.md>)
- [Hive metastore privileges and securable objects (legacy)](<object_privileges/_index.md>)
- [What is the `ANY FILE` securable?](<any_file.md>)
