---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/manage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage alerts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/manage)

<!-- explainer:start -->
> **From Microsoft Learn** - Find, share, govern, and version-control Databricks SQL alerts that already exist in your workspace, including ownership transfer and Git tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/manage](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create an alert, you can find it on the alerts listing page, share it with collaborators, transfer ownership, and track changes with Azure Databricks Git folders. This page covers each of those ongoing management tasks.

## View and organize alerts

Click ![Alerts Icon](<../_media/alerts_icon_0bd986_b59768.png>) **Alerts** in the sidebar to open the alerts listing page.

![The alerts listing page.](<../_media/listing_page_5dd227_d3c87c.png>)

- The **Alerts** tab is open by default and shows all alerts in the workspace. Enter text to filter by name. Use the buttons to filter the list by owner or favorites.
- The **Legacy alerts** tab shows alerts that you created using the previous alerts system.
- **Name** shows the string name of each alert.
- **Status** shows whether the alert status is `TRIGGERED`, `OK`, or `ERROR`.
- **Schedule** shows the last updated time or date.
- **Owner** shows the username of the person who owns the alert.
- **Created at** shows the date and time the alert was created.
  - `TRIGGERED` means that on the most recent execution, the **Value** column in your target query met the **Condition** and **Threshold** you configured. If your alert checks whether "cats" is above 1500, your alert will be triggered as long as "cats" is above 1500.
  - `OK` means that on the most recent query execution, the **Value** column did not meet the **Condition** and **Threshold** you configured. This doesn't mean that the **Alert** was not previously triggered. If your "cats" value is now 1470, your alert will show as `OK`.
  - `ERROR` indicates that an error occurred during alert evaluation.

## How Git integration works with alerts

You can use Azure Databricks Git folders to track and manage changes to alerts. To track alerts with Git, place them in a Azure Databricks Git folder. Newly cloned alerts only appear on the alerts list page or API after a user interacts with them. Their schedules are paused, and users must explicitly resume them.

Databricks Git folders provide a centralized way to manage common Git operations for alerts and other workspace objects. To learn more, see [Azure Databricks Git folders](<../23_Developers/repos.md>).

## Configure alert permissions and transfer alert ownership

Alert permissions determine who can view, run, and edit an alert. Workspace admins can also transfer ownership when an alert's original owner leaves the workspace.

For alert permission levels, see [Alerts ACLs](<../26_Security_compliance/access_control/_index.md>).

1. In the sidebar, click **Alerts**.
2. Click an alert.
3. Click **Share** in the alert detail page to open the **Sharing** dialog.

   ![Manage alert permissions](<../_media/alert_sharing_be4d3f_15c67b.png>)
4. Search for and select the groups and users, and assign the permission level.
5. Click **Add**.

### Transfer ownership of an alert

When you save an alert, you become the alert's owner. If an alert's owner is removed from a workspace, the alert no longer has an owner. A workspace admin user can transfer ownership of an alert to a different user. You can also transfer ownership using the [Permissions API](https://docs.databricks.com/api/workspace/permissions).

1. As a workspace admin, log in to your Azure Databricks workspace.
2. In the sidebar, click **Alerts**.
3. Click an alert.
4. Click the **Share** button at the upper right to open the **Sharing** dialog.
5. Click the gear icon at the upper right and click **Assign new owner**.

   ![Assign new owner](<../_media/assign_new_owner_9cf1c1_b08fe9.png>)
6. Select the user to assign ownership to.
7. Click **Confirm**.
