---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/schedule_subscribe/03_Manage_subscriptions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage scheduled dashboard updates and subscriptions - Manage subscriptions

[← Manage schedules](<02_Manage_schedules.md>) · [Dashboard size limits for subscriptions →](<04_Dashboard_size_limits_for_subscrip.md>) · section 3/5 of [Manage scheduled dashboard updates and subscriptions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to manage scheduled dashboard updates and subscriptions for published AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schedule subscribers receive a snapshot of the current dashboard each time the schedule runs. Subscribers receive dashboard snapshots through email, Slack, or Microsoft Teams. Email subscribers receive a PDF snapshot and can optionally include tabular data from selected dashboard widgets as CSV, TSV, or Excel attachments. Slack and Microsoft Teams channels receive a PNG image snapshot visible directly in the channel, a direct link to open the dashboard in Azure Databricks, and a PDF attachment in the message thread. For dashboards with multiple pages, you can select which pages to include in the PDF attachment using the **Attachments** settings in the schedule.

All scheduled dashboard updates trigger cache refreshes that improve dashboard load times. For dashboards published with individual data permissions, users can opt for refresh-only schedules to benefit from faster performance without receiving notifications, or subscribe to schedules to also receive dashboard snapshots.

### Subscribe to an existing schedule

To subscribe to or manage your participation in an existing schedule:

1. Click **Schedule** in the upper-right corner of the dashboard to view existing schedules.
2. For each schedule, use the drop-down menu to select your preference:
   - **Inactive for me**: Do not participate in this schedule.
   - **Refresh data for me**: Trigger cache refreshes without receiving email notifications (refresh-only).
   - **Refresh data for me & email**: Trigger cache refreshes and receive email notifications.

Important

Subscription lists can contain up to 100 subscribers. A notification destination counts as one subscriber regardless of the number of messages it sends.

### Subscription destinations

Dashboard subscriptions support the following destinations:

- **Email**: Workspace users and email notification destinations receive a PDF snapshot through email. You can optionally include tabular data from selected dashboard widgets as attachments in CSV, TSV, or Excel format. You can configure account users, distribution lists, and external users (such as partners or clients) as email notification destinations.
- **Slack**: Slack channels receive a PNG image snapshot visible directly in the channel, a direct link to open the dashboard in Azure Databricks, and a PDF attachment in the message thread. You can optionally include tabular data from selected dashboard widgets as attachments in CSV, TSV, or Excel format. Workspace admins must configure Slack notification destinations before you can select them as subscribers. See [Configure Slack notifications](<../slack_subscriptions.md>).
- **Microsoft Teams**: Teams channels receive a PNG image snapshot visible directly in the channel, a direct link to open the dashboard in Azure Databricks, and a PDF attachment in the message thread. You can optionally include tabular data from selected dashboard widgets as attachments in CSV, TSV, or Excel format. Workspace admins must configure Microsoft Teams notification destinations before you can select them as subscribers. See [Configure Microsoft Teams notifications](<../teams_subscriptions/_index.md>).

Note

If you cannot add email subscribers, your workspace admin might have turned off email notifications for your workspace. See [AI/BI administration guide](<../admin/_index.md>).

Workspace admins must define notification destinations before they can be selected as subscribers. See [Manage notification destinations](<../../25_Administration/notification_destinations/_index.md>) for email destinations, [Configure Slack notifications](<../slack_subscriptions.md>) for Slack destinations, and [Configure Microsoft Teams notifications](<../teams_subscriptions/_index.md>) for Microsoft Teams destinations.

You can add and remove other subscribers to receive updates if you have at least CAN EDIT permissions on the dashboard. You can add and remove yourself as a subscriber to an existing schedule if you have at least CAN VIEW permissions on the dashboard.

### Data attachments

Email, Slack, and Microsoft Teams subscriptions can include optional data attachments. You can configure these subscriptions to deliver the tabular data from selected widgets as a CSV, TSV, or Excel file. This option applies to all three destinations.

To add data attachments when creating or editing a schedule:

1. Click **Attachments** to expand the setting.
2. Choose the tabular data that you want to include from the **Include data** drop-down.
3. Choose the file type for the data attachment.

The following details apply to data attachments:

- **Supported formats:** CSV, TSV, or Excel (Excel exports are limited to 100,000 rows)
- **Supported widgets:** Any widget with underlying query results, including table, pivot table, and visualization widgets such as bar charts and line charts
- **Applied filters:** You can optionally include the dashboard's applied filters as a separate data attachment, so recipients can see which filters shaped the attached data

To deliver attachments to a Slack or Microsoft Teams channel, a workspace admin must first configure that channel as a notification destination. See [Configure Slack notifications](<../slack_subscriptions.md>) or [Configure Microsoft Teams notifications](<../teams_subscriptions/_index.md>).

For size limits that apply to data attachments, see [Dashboard subscription limits](<../limits.md#subscription-limits>).

### Subscribe a Slack or Microsoft Teams channel

Before you can subscribe Slack or Microsoft Teams channels, workspace admins must configure notification destinations. See [Configure Slack notifications](<../slack_subscriptions.md>) for Slack destinations, and [Configure Microsoft Teams notifications](<../teams_subscriptions/_index.md>) for Microsoft Teams destinations.

To subscribe a Slack or Teams channel:

1. Click **Schedule** in the upper-right corner of the dashboard.
2. Create a new schedule or edit an existing schedule:
   - To create a new schedule, enter the schedule name, frequency, and filter values, then click **Create**.
   - To edit an existing schedule, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the schedule and select **Edit**.
3. In the schedule configuration, click **Subscribers**.
4. Type to search for and select the notification destination.
5. Click **Save**.

When the schedule runs, a notification is posted to the configured Slack or Teams channel.

![Example of a Slack notification showing a dashboard snapshot](<../../_media/slack_notification_786a73_148e1e.png>)

If you encounter issues, see [Troubleshooting](<../slack_subscriptions.md#troubleshooting>) or Slack and [Troubleshooting](<../teams_subscriptions/03_Troubleshooting.md#troubleshooting>) for Microsoft Teams.

### Subscribe other users

To subscribe other users, do the following:

1. Click **Subscribe** in the upper-right corner of the dashboard. The **Schedules** dialog appears.
2. Identify the schedule that you want to add subscribers to. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of that schedule. Then, click **Edit**.

If you have CAN VIEW access to a dashboard that has an assigned schedule, you can subscribe yourself to receive updates each time a scheduled run occurs.

To subscribe yourself to an existing schedule, do the following:

1. Click **Subscribe** in the upper-right corner of the dashboard. The **Schedules** dialog shows all schedules for the dashboard.
2. Click **Subscribe** to the right of the schedule you choose.

If you cannot add yourself as a subscriber, the following reasons might apply:

- A workspace admin has turned off the **Enable dashboard subscriptions** option for the workspace.

  This setting supersedes all others. If the workspace admin has turned this setting off, dashboard editors can still assign a schedule, but no subscribers can be assigned.
- You do not have permission to access the workspace.

  Account users can only be added as subscribers as a notification destination. There is no **Subscribe** button on the dashboard for account users.
- No schedules have been defined.

  For dashboards without a defined schedule, workspace users with CAN VIEW or CAN RUN access to a dashboard cannot interact with the **Subscribe** button.

### Unsubscribe from email updates

Subscribers can choose to stop receiving notifications by unsubscribing from the schedule.

- To unsubscribe using the dashboard UI, do the following:
  1. Click **Subscribe** in the upper-right corner of the dashboard. The **Schedules** dialog shows all schedules for the dashboard.
  2. Click **Subscribed** to unsubscribe. The button text changes to **Subscribe**.
- Use the **Unsubscribe** link in the email footer to unsubscribe from scheduled updates.

Note

When a user who is included in a larger distribution list set up for email notifications chooses to unsubscribe using the link in the email footer, the action unsubscribes the entire distribution list. The group as a whole is removed from the subscription and will not receive future PDF snapshot updates.
