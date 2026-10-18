---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/schedule_subscribe/01_Create_a_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage scheduled dashboard updates and subscriptions - Create a schedule

[← overview](<_index.md>) · [Manage schedules →](<02_Manage_schedules.md>) · section 1/5 of [Manage scheduled dashboard updates and subscriptions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to manage scheduled dashboard updates and subscriptions for published AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a schedule for dashboard updates, you set a periodic cadence that pulls the freshest data and, for dashboards published with shared data permissions, refreshes the shared cache.

For each scheduled dashboard update, the following occurs:

- All SQL logic that defines datasets runs on the designated time interval.
- Results populate the query result cache and help to improve initial dashboard load time.

### Benefits of shared data permissions for scheduled updates

Dashboards published with [shared data permissions](<../share/_index.md>) provide better performance and cache efficiency compared to individual data permissions:

- **Shared cache:** Scheduled updates populate a shared query result cache that all dashboard viewers can access, significantly improving load times for all users.
- **Individual cache refresh:** Even when a dashboard is published with individual data permissions, users can opt for refresh-only schedules to trigger cache refreshes or subscribe to schedules with notifications. This ensures their personal cache stays up-to-date and reduces load times when they access the dashboard.
- **Reduced query load:** Because results are cached and shared, the underlying SQL queries run less frequently, reducing compute costs and warehouse load.

Users can choose refresh-only schedules to benefit from cache refreshes without receiving notifications, or subscribe to schedules to also receive dashboard snapshots via email, Slack, or Microsoft Teams.

To create a schedule:

1. Click **Schedule** in the upper-right corner of the dashboard.

   ![Add schedule dialog](<../../_media/add_schedule_25af76_aa52b0.png>)
2. Use the drop-down selectors to specify the frequency, start time, and time zone.

   Optionally, select the **Show cron syntax** checkbox to edit the schedule in [Quartz Cron Syntax](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html).
3. (Optional) Click **Advanced settings** to configure additional options:

   - **Name**: Enter a name identifier for your new schedule.
   - **SQL warehouse**: Choose a different SQL warehouse for scheduled runs. By default, the SQL warehouse used to create and run the dashboard is also used in the scheduled run.
   - Select **Use current filter selections** to apply the current filter selections during a scheduled run.
   - **Custom email subject**: Enter a custom subject line for subscription email notifications.
   - **Subscribers**: Add users or notification destinations to notify after each scheduled run. See [Subscription destinations](#subscription-destinations).
   - **Attachments**: Expand to configure what is attached to subscription emails.
     - **Include pages**: Select which dashboard pages to include as PDF attachments. Pages are attached in the selected order.
     - **Include data**: Select widgets to include as data attachments and choose an export format (CSV, TSV, or Excel).

   ![Add advanced settings for schedules.](<../../_media/schedule_advanced_settings_5405e1_9bbcb4.png>)
4. Click **Create**. The **Schedules** dialog appears and shows the schedule you created. If other schedules exist for this dashboard, the dialog also shows those.

Note

For schedules with a defined start time, the refresh cadence begins at that time each day. For example, a schedule set to run every 4 hours starting at 15:10 runs at 15:10, 19:10, 23:10, and so on, continuing until 15:09 the following day. The cadence then resets and begins again at 15:10.
