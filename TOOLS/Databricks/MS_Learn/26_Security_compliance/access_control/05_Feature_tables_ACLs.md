---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/05_Feature_tables_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Feature tables ACLs

[← Lakebase project ACLs](<04_Lakebase_project_ACLs.md>) · [Job ACLs →](<06_Job_ACLs.md>) · section 5/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table describes how to control access to feature tables in workspaces that are not enabled for Unity Catalog. If your workspace is enabled for Unity Catalog, use [Unity Catalog privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>) instead.

Note

- Feature Store access control does not govern access to the underlying [Delta table](<../../21_Tables/delta/_index.md>), which is governed by [table access control](<../../27_Unity_Catalog/table_acls.md>).
- For more information about workspace feature table permissions, see [Access control (legacy)](<../../15_Machine_learning/access_control.md>).

| Ability | CAN VIEW METADATA | CAN EDIT METADATA | CAN MANAGE |
| --- | --- | --- | --- |
| Read feature table | ✓ | ✓ | ✓ |
| Search feature table | ✓ | ✓ | ✓ |
| Publish feature table to online store | ✓ | ✓ | ✓ |
| Write features to feature table |  | ✓ | ✓ |
| Update description of feature table |  | ✓ | ✓ |
| Modify permissions |  |  | ✓ |
| Delete feature table |  |  | ✓ |

## File ACLs

| Ability | NO PERMISSIONS | CAN VIEW\* | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| Read file |  | ✓ | ✓ | ✓ | ✓ |
| Comment |  | ✓ | ✓ | ✓ | ✓ |
| Attach and detach file |  |  | ✓ | ✓ | ✓ |
| Run file interactively |  |  | ✓ | ✓ | ✓ |
| Edit file |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ |

\* The workspace UI refers to view-only access as CAN VIEW, while the Permissions API uses CAN READ to represent the same level of access.

## Folder ACLs

| Ability | NO PERMISSIONS | CAN VIEW\* | CAN EDIT | CAN RUN | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| List objects in folder | ✓ | ✓ | ✓ | ✓ | ✓ |
| View objects in folder |  | ✓ | ✓ | ✓ | ✓ |
| Clone and export items |  |  | ✓ | ✓ | ✓ |
| Run objects in the folder |  |  |  | ✓ | ✓ |
| Create, import, and delete items |  |  |  |  | ✓ |
| Move and rename items |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  | ✓ |

\* The workspace UI refers to view-only access as CAN VIEW, while the Permissions API uses CAN READ to represent the same level of access.

## Genie Code chat ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN MANAGE |
| --- | --- | --- | --- |
| View chat thread |  | ✓ | ✓ |
| Add new prompts and edit the chat thread |  |  | ✓ |
| Make a copy of the chat thread |  |  | ✓ |
| Rename the chat thread |  |  | ✓ |
| Delete the chat thread |  |  | ✓ |
| Modify permissions |  |  | ✓ |

## Genie Agent ACLs

| Ability | NO PERMISSIONS | CAN VIEW | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| See in Genie Agent list |  | ✓ | ✓ | ✓ | ✓ |
| Ask questions in the Genie Agent |  | ✓ | ✓ | ✓ | ✓ |
| Provide response feedback |  | ✓ | ✓ | ✓ | ✓ |
| Upload files to a conversation |  | ✓ | ✓ | ✓ | ✓ |
| Add or edit instructions |  |  |  | ✓ | ✓ |
| Add or edit sample questions |  |  |  | ✓ | ✓ |
| Add or remove included tables |  |  |  | ✓ | ✓ |
| Monitor a space |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  | ✓ |
| Delete space |  |  |  |  | ✓ |
| View other users' conversations |  |  |  |  | ✓ |

Note

For a Genie Agent, CAN VIEW and CAN RUN grant the same abilities.

## Git folder ACLs

| Ability | NO PERMISSIONS | CAN READ | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| List assets in a folder | ✓ | ✓ | ✓ | ✓ | ✓ |
| View assets in a folder |  | ✓ | ✓ | ✓ | ✓ |
| Clone and export assets |  | ✓ | ✓ | ✓ | ✓ |
| Run executable assets in folder |  |  | ✓ | ✓ | ✓ |
| Edit and rename assets in a folder |  |  |  | ✓ | ✓ |
| Create a branch in a folder |  |  |  |  | ✓ |
| Switch branches in a folder |  |  |  |  | ✓ |
| Pull or push a branch into a folder |  |  |  |  | ✓ |
| Create, import, delete, and move assets |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  | ✓ |
