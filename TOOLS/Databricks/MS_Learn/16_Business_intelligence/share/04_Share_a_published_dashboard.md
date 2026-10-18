---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/04_Share_a_published_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - Share a published dashboard

[← Publish a dashboard](<03_Publish_a_dashboard.md>) · [Use a service principal to publish and share dashboards →](<05_Use_a_service_principal_to_publish.md>) · section 4/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Published dashboards can be shared with the following:

- Specific users and groups in your workspace
- Specific users and groups in your Azure Databricks account
- All users in your Azure Databricks account

If you want to share with everyone in your Azure Databricks account, use the sharing setting: **Anyone in my account can view**. If you want to share with everyone in your workspace, use the system group: **All workspace users**.

Use the following steps to share your dashboard:

1. Open a draft or published dashboard.
2. Click **Share**, then use the **Sharing** dialog to set permissions for users and groups in your account.

   - At the top of the dialog, enter users and groups that you want to share with. You can assign specific permission levels, such as CAN EDIT and CAN MANAGE. Then, click **Add**.
   - To quickly assign view access for anyone in your Azure Databricks account, use the **Sharing settings** option at the bottom of the **Sharing** dialog.

   ![Sharing dialog showing settings for organization-wide sharing](<../../_media/lakeview_sharing_dialog_fab080_3ea546.png>)

   Users need access to the workspace to manage or edit a dashboard. Workspace admins can add users to the workspace. See [Manage users](<../../25_Administration/users/_index.md>).

   Note

   Users who do not have access to the workspace are limited to CAN RUN permissions. If you grant elevated permissions, such as CAN EDIT, to a user who does not have workspace access, those permissions appear in the **Sharing** dialog, but their actual permissions are limited to CAN RUN. Elevated permissions cannot be applied unless the user is added to the workspace. If the user is assigned a higher permission level and is later added to the workspace, they can interact with dashboards according to the assigned permission. See [Dashboard ACLs](<../../26_Security_compliance/access_control/_index.md>) for more information on dashboard permission levels.
3. Share the link with users.

   - Click **Copy link** near the bottom of the **Sharing** dialog to copy a shareable URL for the published dashboard.
   - Optionally, you can embed your dashboard in a different website or application.
