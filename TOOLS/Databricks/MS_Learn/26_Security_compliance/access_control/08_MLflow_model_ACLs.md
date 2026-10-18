---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/08_MLflow_model_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - MLflow model ACLs

[← MLflow experiment ACLs](<07_MLflow_experiment_ACLs.md>) · [SQL warehouse ACLs →](<09_SQL_warehouse_ACLs.md>) · section 8/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table describes how to control access to registered models in workspaces that are not enabled for Unity Catalog. If your workspace is enabled for Unity Catalog, use [Unity Catalog privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>) instead.

| Ability | NO PERMISSIONS | CAN READ | CAN EDIT | CAN MANAGE STAGING VERSIONS | CAN MANAGE PRODUCTION VERSIONS | CAN MANAGE |
| --- | --- | --- | --- | --- | --- | --- |
| View model details, versions, stage transition requests, activities, and artifact download URIs |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Request a model version stage transition |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Add a version to a model |  |  | ✓ | ✓ | ✓ | ✓ |
| Update model and version description |  |  | ✓ | ✓ | ✓ | ✓ |
| Add or edit tags |  |  | ✓ | ✓ | ✓ | ✓ |
| Transition model version between stages |  |  |  | ✓ | ✓ | ✓ |
| Approve a transition request |  |  |  | ✓ | ✓ | ✓ |
| Cancel a transition request |  |  |  |  |  | ✓ |
| Rename model |  |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  |  | ✓ |
| Delete model and model versions |  |  |  |  |  | ✓ |

## Notebook ACLs

| Ability | NO PERMISSIONS | CAN VIEW\* | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View cells |  | ✓ | ✓ | ✓ | ✓ |
| Comment |  | ✓ | ✓ | ✓ | ✓ |
| Run using %run or notebook workflows |  | ✓ | ✓ | ✓ | ✓ |
| Attach and detach notebooks |  |  | ✓ | ✓ | ✓ |
| Run commands |  |  | ✓ | ✓ | ✓ |
| Edit cells |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ |

\* The workspace UI refers to view-only access as CAN VIEW, while the Permissions API uses CAN READ to represent the same level of access.

## Pool ACLs

| Ability | NO PERMISSIONS | CAN ATTACH TO | CAN MANAGE |
| --- | --- | --- | --- |
| Attach cluster to pool |  | ✓ | ✓ |
| Delete pool |  |  | ✓ |
| Edit pool |  |  | ✓ |
| Modify permissions |  |  | ✓ |

## Query ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View own queries |  | ✓ | ✓ | ✓ | ✓ |
| See in query list |  | ✓ | ✓ | ✓ | ✓ |
| View query text |  | ✓ | ✓ | ✓ | ✓ |
| View query result |  | ✓ | ✓ | ✓ | ✓ |
| Refresh query result (or choose different parameters) |  |  | ✓ | ✓ | ✓ |
| Include the query in a dashboard |  |  | ✓ | ✓ | ✓ |
| Change SQL warehouse or data source |  |  | ✓ | ✓ | ✓ |
| Edit query text |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ |
| Delete query |  |  |  |  | ✓ |

## Legacy SQL editor query ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View own queries |  | ✓ | ✓ | ✓ | ✓ |
| See in query list |  | ✓ | ✓ | ✓ | ✓ |
| View query text |  | ✓ | ✓ | ✓ | ✓ |
| View query result |  | ✓ | ✓ | ✓ | ✓ |
| Refresh query result (or choose different parameters) |  |  | ✓ | ✓ | ✓ |
| Include the query in a dashboard |  |  | ✓ | ✓ | ✓ |
| Edit query text |  |  |  | ✓ | ✓ |
| Change SQL warehouse or data source |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  | ✓ |
| Delete query |  |  |  |  | ✓ |

## Secret ACLs

| Ability | READ | WRITE | MANAGE |
| --- | --- | --- | --- |
| Read the secret scope | ✓ | ✓ | ✓ |
| List secrets in the scope | ✓ | ✓ | ✓ |
| Write to the secret scope |  | ✓ | ✓ |
| Modify permissions |  |  | ✓ |

## Serving endpoint ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN QUERY | CAN MANAGE |
| --- | --- | --- | --- | --- |
| Get endpoint |  | ✓ | ✓ | ✓ |
| List endpoint |  | ✓ | ✓ | ✓ |
| Query endpoint |  |  | ✓ | ✓ |
| Update endpoint config |  |  |  | ✓ |
| Delete endpoint |  |  |  | ✓ |
| Modify permissions |  |  |  | ✓ |
