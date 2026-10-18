---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy/01_View_and_organize_alerts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts? - View and organize alerts

[← overview](<_index.md>) · [Create an alert →](<02_Create_an_alert.md>) · section 1/5 of [What are legacy alerts?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use one of the following options to access alerts:

- Click the ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar to view alerts in the **Home** folder, where they are stored by default. Users can organize alerts into folders in the workspace browser along with other Databricks objects.
- Click the ![Alerts Icon](<../../_media/alerts_icon_0bd986_b59768.png>) **Alerts** in the sidebar to view the alerts listing page.

By default, objects are sorted in reverse chronological order. You can reorder the list by clicking the column headings. Click the **All alerts** tab near the top of the screen to view all alerts in the workspace. Click the **My alerts** tab to view alerts where you are the owner.

- **Name** shows the string name of each alert.
- **State** shows whether the alert status is `TRIGGERED`, `OK`, or `UNKNOWN`.
- **Last Updated** shows the last updated time or date.
- **Created at** shows the date and time the alert was created.
  - `TRIGGERED` means that on the most recent execution, the Value column in your target query met the Condition and Threshold you configured. If your alert checks whether “cats” is above 1500, your alert will be triggered as long as “cats” is above 1500.
  - `OK` means that on the most recent query execution, the Value column did not meet the Condition and Threshold you configured. This doesn’t mean that the Alert was not previously triggered. If your “cats” value is now 1470, your alert will show as `OK`.
  - `UNKNOWN` means Databricks does not have enough data to evaluate the alert
    criteria. You will see this status immediately after creating your Alert and until the query has executed. You will also see this status if there was no data in the query result or if the most recent query result doesn’t include the *Value Column* you configured.

## Refresh an alert

The **Refresh** button on an alert runs the alert's underlying query and evaluates the alert state against the results, updating the displayed state. Refreshing does not send a notification, even if the state changes to `TRIGGERED`. Databricks sends notifications only when the alert runs on its schedule. See [Notification frequency](#notification-frequency).
