---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/schedule_subscribe/02_Manage_schedules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage scheduled dashboard updates and subscriptions - Manage schedules

[← Create a schedule](<01_Create_a_schedule.md>) · [Manage subscriptions →](<03_Manage_subscriptions.md>) · section 2/5 of [Manage scheduled dashboard updates and subscriptions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to manage scheduled dashboard updates and subscriptions for published AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To edit, pause, or delete a schedule:

1. Click **Schedule** in the upper-right corner of the dashboard. A list of schedules for the dashboard appears.
2. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the schedule that you want to manage.
3. Click **Edit**, **Pause**, or **Delete**.

- **Edit:** Opens the scheduling UI. Use the UI to adjust the schedule and then save.
- **Pause** or **Resume:** Sets whether the schedule is active or paused. Paused schedules retain their configuration and subscriber settings, but the dashboard does not update or send notifications until the schedule is resumed.
- **Delete:** Removes the schedule and all subscriber settings.

To run a schedule immediately, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the schedule and select **Run now**. Running a schedule now updates the dashboard and sends notifications without changing its regular cadence.

### View schedule run history

The schedule list shows the outcome of recent runs, so you can confirm that a schedule is working without waiting for the next notification.

1. Click **Schedule** in the upper-right corner of the dashboard. A list of schedules for the dashboard appears.
2. Find the row for the schedule that you want to check. The run history indicators appear to the right of the schedule details, with the most recent run on the right.
3. Hover over a run indicator to see the run ID, start time, end time, and status for that run.

Each indicator reports whether the run succeeded, failed, or was skipped because the schedule had already reached its limit for concurrent runs. Runs that are still in progress or waiting to start also appear. A dash marks a position with no run.
