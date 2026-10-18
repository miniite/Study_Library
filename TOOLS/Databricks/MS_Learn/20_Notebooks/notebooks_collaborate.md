---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebooks_collaborate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-collaborate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collaborate using Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-collaborate)

<!-- explainer:start -->
> **From Microsoft Learn** - Collaborate in Databricks notebooks: share notebooks, set permissions, edit in real time, and discuss code with inline comments, @mentions, and Genie Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-collaborate](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebooks-collaborate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share a Databricks notebook with coworkers, control access with five permission levels, edit together in real time, and leave comments on code.

Note

Access control is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

## Share a notebook

To share a notebook with a coworker, click ![Notebook header share button.](<../_media/nb_header_share_506ee0_16edb2.png>) at the top of the notebook. The Sharing dialog opens, which you can use to select who to share the notebook with and what level of access they have.

You can also manage permissions in a fully automated setup using [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_permissions](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/permissions#notebook-usage).

### Real-time collaboration

Multiple users can edit the same cell simultaneously and can view each other's edits.

## Notebook permissions

Warning

Only run code in someone else's notebook if you trust the owner of that notebook.

You can assign five permission levels to notebooks: NO PERMISSIONS, CAN READ, CAN RUN, CAN EDIT, and CAN MANAGE. The table lists the abilities for each permission.

| Ability | NO PERMISSIONS | CAN READ | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View cells |  | x | x | x | x |
| Comment |  | x | x | x | x |
| Run via %run or notebook workflows |  | x | x | x | x |
| Attach notebooks |  |  | x | x | x |
| Run commands |  |  | x | x | x |
| Edit cells |  |  |  | x | x |
| Apply tags |  |  |  | x | x |
| Modify permissions |  |  |  |  | x |

Workspace admins have the CAN MANAGE permission on all notebooks in their workspace. Users automatically have the CAN MANAGE permission for notebooks they create.

## Manage notebook permission with folders

You can manage notebook permissions by adding notebook to folders. Notebooks in a folder inherit all permissions settings of that folder. For example, a user that has CAN RUN permission on a folder has CAN RUN permission on the queries in that folder. To learn about configuring permissions on folders, see [Folder ACLs](<../26_Security_compliance/access_control/_index.md>).

To learn more about organizing notebooks into folders, see [Workspace browser](<../05_Workspace_UI/workspace_browser.md>).

## Code comments

You can have discussions with collaborators using the comments feature. To mention users directly in comments, type “@” followed by their username. Users are notified of relevant comment activity through email.

To toggle the Comments sidebar, click the **Comments** icon ![Toggle notebook comments.](<../_media/nb_header_comments_d7bdee_09a4ac.png>) in the notebook's right sidebar.

To add a comment to code:

1. Highlight the code section and click the comment bubble:

   ![Open comments icon.](<../_media/cell_comment_icon_113e56_8ab1dd.png>)
2. Add your comment and click **Comment**.

   ![Add comment control.](<../_media/save_comment_458950_e289cd.png>)

To edit, delete, or link to a comment, click the kebab menu and select an action.

![Edit comment control.](<../_media/edit_comment_6fdd89_db3bb8.png>)

### Get help from Genie Code in comments

You can mention Genie Code in a comment to get AI help without leaving the comment thread. In a comment or reply, type `@` and select **Genie Code**, enter your request, then click **![Send icon.](<../_media/sendicon_fa8bcd_b1884e.svg>) Send** or **Reply**. Genie Code posts a reply in the comment thread, so you can ask it to explain the highlighted code, suggest a fix, or answer a question about the cell.
