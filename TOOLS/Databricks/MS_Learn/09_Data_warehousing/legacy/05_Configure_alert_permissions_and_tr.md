---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy/05_Configure_alert_permissions_and_tr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts? - Configure alert permissions and transfer alert ownership

[← Notification frequency](<04_Notification_frequency.md>) · [overview ↑](<_index.md>) · section 5/5 of [What are legacy alerts?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have at least CAN MANAGE permission on a query to share queries. For alert permission levels, see [Alerts ACLs](<../../26_Security_compliance/access_control/_index.md>).

1. In the sidebar, click **Alerts**.
2. Click an alert.
3. Click the ![Share Button](<../../_media/share_button_33a08f_d26667.png>) button at the top right to open the **Sharing** dialog.

   ![Manage alert permissions](<../../_media/alert_sharing_be4d3f_15c67b.png>)
4. Search for and select the groups and users, and assign the permission level.
5. Click **Add**.

### Transfer ownership of an alert

When you save an alert, you become the alert’s owner. If an alert’s owner is removed from a workspace, the alert no longer has an owner. A workspace admin user can transfer ownership of an alert to a different user. Service principals and groups cannot be assigned ownership of a alert. You can also transfer ownership using the [Permissions API](https://docs.databricks.com/api/workspace/permissions).

1. As a workspace admin, log in to your Azure Databricks workspace.
2. In the sidebar, click **Alerts**.
3. Click an alert.
4. Click the **Share** button at the top right to open the **Sharing** dialog.
5. Click on the gear icon at the top right and click **Assign new owner**.

   ![Assign new owner](<../../_media/assign_new_owner_9cf1c1_b08fe9.png>)
6. Select the user to assign ownership to.
7. Click **Confirm**.
