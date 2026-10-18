---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/schedule-query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule a query

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/schedule-query)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to schedule queries in Databricks SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/schedule-query](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/schedule-query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use scheduled query executions to update your dashboards or enable routine alerts. By default, your queries do not have a schedule.

Note

If an alert uses your query, the alert runs on its own refresh schedule and does not use the query schedule.

To set the schedule:

1. In the SQL editor, click **Schedule**>**Add schedule** to open a menu with schedule settings.

   ![Schedule interval](<../_media/schedule_modal_cdfa22_a815b1.png>)
2. Choose when to run the query.

   - Use the dropdown pickers to specify the frequency, period, starting time, and time zone. Optionally, select the **Show cron syntax** checkbox to edit the schedule in [Quartz Cron Syntax](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html).
   - Choose **More options** to show optional settings. You can also choose:
     - A name for the schedule.
     - A SQL warehouse to power the query. By default, the SQL warehouse used for ad hoc query execution is also used for a scheduled job. Use this optional setting to select a different warehouse to run the scheduled query.
3. Click **Create**.
   Your query will run automatically according to the schedule. If you experience a scheduled query not executing according to its schedule, you should manually trigger the query to make sure it doesn't fail.

   If a query execution fails during a scheduled run, Azure Databricks retries with a back-off algorithm. This means that retries happen less frequently as failures persist. With persistent failures, the next retry might exceed the scheduled interval.

   After you create a schedule, the label on the **Schedule** button reads **Schedule(#)**, where the **#** is the number of scheduled events that are visible to you. You cannot see schedules that have not been shared with you.

   Important

   New schedules are not automatically shared with other users, even if those users have access to the query. To make scheduled runs and results visible to other users, use the sharing settings described in the next step.
4. Share the schedule

   Query permissions are not linked to schedule permissions. After creating your scheduled run interval, edit the schedule permissions to provide access to other users.

   - Click **Schedule(#)**.
   - Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Edit schedule permissions**.
   - Choose a user or group from the drop-down menu in the dialog.
   - Choose CAN VIEW to allow the selected users to view the results of scheduled runs.

## Refresh behavior and execution context

When a query is “Run as Owner” and a schedule is added, the query owner's credential is used for execution, and anyone with at least CAN RUN sees the results of those refreshed queries.

When a query is “Run as Viewer” and a schedule is added, the schedule owner's credential is used for execution. Only the users with appropriate schedule permissions see the results of the refreshed queries; all other viewers must manually refresh to see updated query results.
