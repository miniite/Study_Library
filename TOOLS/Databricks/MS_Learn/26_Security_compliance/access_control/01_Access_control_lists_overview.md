---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/01_Access_control_lists_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Access control lists overview

[← overview](<_index.md>) · [Compute ACLs →](<02_Compute_ACLs.md>) · section 1/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks, you can use access control lists (ACLs) to configure permission to access workspace level objects. Workspace admins have the CAN MANAGE permission on all objects in their workspace, which gives them the ability to manage permissions on all objects in their workspaces. Users automatically have the CAN MANAGE permission for objects that they create.

For an example of how to map typical personas to workspace-level permissions, see the [Proposal for Getting Started With Databricks Groups and Permissions](https://www.databricks.com/discover/pages/access-control).

### Manage access control lists with folders

You can manage workspace object permissions by adding objects to folders. Objects in a folder inherit all permissions settings of that folder. For example, a user that has the CAN RUN permission on a folder has CAN RUN permission on the alerts in that folder.

If you grant a user access to an object inside the folder, they can view the parent folder's name, even if they do not have permissions on the parent folder. For example, a notebook named `test1.py` is in a folder named `Workflows`. If you grant a user CAN VIEW on `test1.py` and no permissions on `Workflows`, the user can see that the parent folder is named `Workflows`. The user cannot view or access any other objects in the `Workflows` folder unless they have been granted permissions on them.

To learn about organizing objects into folders, see [Workspace browser](<../../05_Workspace_UI/workspace_browser.md>).

Note

In an upcoming release, account group membership also affects workspace object permissions. Members inherit permissions on workspace objects, such as jobs, notebooks, and folders, from all account groups of which they are a member, regardless of whether those groups are assigned to the workspace. Use the [Orphaned permissions analysis notebook](https://docs.databricks.com/auth/orphaned-permissions-analysis.html) to review permission grants in your workspaces. See [Workspace object permissions will soon be inherited from all account groups](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#workspace-permission-inheritance).

## Alerts ACLs

| Ability | NO PERMISSIONS | CAN RUN | CAN MANAGE |
| --- | --- | --- | --- |
| See in alert list |  | ✓ | ✓ |
| View alert and result |  | ✓ | ✓ |
| Manually trigger alert run |  | ✓ | ✓ |
| Subscribe to notifications |  | ✓ | ✓ |
| Edit alert |  |  | ✓ |
| Modify permissions |  |  | ✓ |
| Delete alert |  |  | ✓ |
