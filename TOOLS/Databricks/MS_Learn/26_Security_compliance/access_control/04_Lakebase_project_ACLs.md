---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/04_Lakebase_project_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Lakebase project ACLs

[← Database instance ACLs](<03_Database_instance_ACLs.md>) · [Feature tables ACLs →](<05_Feature_tables_ACLs.md>) · section 4/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These ACL tables show permissions for Lakebase (Autoscaling) projects.

For Lakebase (Provisioned) permissions, see [Database instance ACLs](#database-instance).

Note

- Workspace admins automatically inherit the CAN MANAGE permission on all Lakebase project resources.
- All workspace users automatically inherit the CAN CREATE permission. This permission cannot be assigned or removed.
- To grant access to other individuals, groups, or service principals, assign the CAN MANAGE or CAN USE permission.

### Project ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| View project |  | ✓ | ✓ | ✓ |
| Create project |  | ✓ | ✓ | ✓ |
| Delete project |  |  |  | ✓ |
| Update project |  |  |  | ✓ |
| View connection URI |  |  | ✓ | ✓ |
| List projects |  | ✓ | ✓ | ✓ |
| View project limits |  | ✓ | ✓ | ✓ |

### Branch ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| List project branches |  | ✓ | ✓ | ✓ |
| Create project branch |  |  |  | ✓ |
| Count project branches |  | ✓ | ✓ | ✓ |
| Create branch database |  |  | ✓ | ✓ |
| Create branch role |  |  | ✓ | ✓ |
| Delete project branch |  |  |  | ✓ |
| Delete branch database |  |  | ✓ | ✓ |
| Delete branch role |  |  | ✓ | ✓ |
| Delete project branches |  |  |  | ✓ |
| Finalize restore branch |  |  |  | ✓ |
| View project branch |  | ✓ | ✓ | ✓ |
| View branch database |  | ✓ | ✓ | ✓ |
| View branch role |  | ✓ | ✓ | ✓ |
| View branch role password |  |  | ✓ | ✓ |
| View branch schema |  | ✓ | ✓ | ✓ |
| List branch databases |  | ✓ | ✓ | ✓ |
| List branch endpoints |  | ✓ | ✓ | ✓ |
| List branch roles |  | ✓ | ✓ | ✓ |
| Reset project branch |  |  |  | ✓ |
| Reset branch role password |  |  | ✓ | ✓ |
| Reset branch to parent |  |  |  | ✓ |
| Restore project branch |  |  |  | ✓ |
| Set default project branch |  |  |  | ✓ |
| Update project branch |  |  |  | ✓ |
| Update branch database |  |  | ✓ | ✓ |

### Snapshot ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| List snapshots |  | ✓ | ✓ | ✓ |
| Create snapshot |  |  | ✓ | ✓ |
| View snapshot schedule |  | ✓ | ✓ | ✓ |
| Set snapshot schedule |  |  | ✓ | ✓ |
| Delete snapshot |  |  |  | ✓ |
| Update snapshot |  |  |  | ✓ |
| Restore snapshot |  |  |  | ✓ |

### Endpoint ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| List project endpoints |  | ✓ | ✓ | ✓ |
| Create project endpoint |  |  |  | ✓ |
| Delete project endpoint |  |  |  | ✓ |
| View project endpoint |  | ✓ | ✓ | ✓ |
| Restart project endpoint |  |  |  | ✓ |
| Start project endpoint |  |  |  | ✓ |
| Suspend project endpoint |  |  |  | ✓ |
| Update project endpoint |  |  |  | ✓ |

### Operation ACLs

| Ability | NO PERMISSIONS | CAN CREATE | CAN USE | CAN MANAGE |
| --- | --- | --- | --- | --- |
| View project operations |  | ✓ | ✓ | ✓ |
| List project operations |  | ✓ | ✓ | ✓ |
| List running project operations |  | ✓ | ✓ | ✓ |

## Lakeflow pipelines ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN RUN | CAN MANAGE | IS OWNER |
| --- | --- | --- | --- | --- | --- |
| View pipeline details and list pipeline |  | ✓ | ✓ | ✓ | ✓ |
| View Spark UI and driver logs |  | ✓ | ✓ | ✓ | ✓ |
| Start and stop a pipeline update |  |  | ✓ | ✓ | ✓ |
| Stop pipeline clusters directly |  |  | ✓ | ✓ | ✓ |
| Edit pipeline settings |  |  |  | ✓ | ✓ |
| Delete the pipeline |  |  |  | ✓ | ✓ |
| Purge runs and experiments |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  | ✓ | ✓ |
