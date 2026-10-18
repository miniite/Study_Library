---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy/02_Create_an_alert"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts? - Create an alert

[← View and organize alerts](<01_View_and_organize_alerts.md>) · [Alert aggregations →](<03_Alert_aggregations.md>) · section 2/5 of [What are legacy alerts?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to create an alert on a single column of a query.

Important

- Alerts leveraging queries with [parameters](<../query_parameters.md>) use the default value specified in the SQL editor for each parameter.

1. Do one of the following:

   - Click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar and select **Alert**.
   - Click ![Alerts Icon](<../../_media/alerts_icon_0bd986_b59768.png>) **Alerts** in the sidebar and click the **+ New Alert** button.
   - Click ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar and click **+ Create Alert**.
2. In the **Query** field, search for a target query.

   ![Target query](<../../_media/new_alert_query_search_495891_4c4f8f.png>)

   To alert on multiple columns, you need to modify your query. See [Alert aggregations](#alert-multiple-columns).
3. In the **Trigger condition** field, configure the alert.

   - The **Value column** drop-down controls which field of your query result is evaluated. Alert conditions can be set on the first value of a column in the query result, or you can choose to set an aggregation across all the rows of a single column, such as SUM or AVERAGE.

     ![Alert aggregations](<../../_media/alert_aggregation_bc368f_447146.png>)
   - The **Operator** drop-down controls the logical operation to be applied.
   - The **Threshold value** text input is compared against the Value column using the Condition you specify.

   ![Trigger conditions](<../../_media/trigger_condition_3880b1_e0cf3e.png>)
4. Click **Preview alert** to preview the alert and test whether the alert would trigger with the current data.
5. In the **When alert is triggered, send notification** field, select how many notifications are sent when your alert is triggered:

   - **Just once**: Send a notification when the [alert status](#view-alerts) changes from `OK` to `TRIGGERED`.
   - **Each time alert is evaluated**: Send a notification whenever the alert status is `TRIGGERED` regardless of its status at the previous evaluation.
   - **At most every**: Send a notification whenever the alert status is `TRIGGERED` at a specific interval. This choice lets you avoid notification spam for alerts that trigger often.

   Regardless of which notification setting you choose, you receive a notification whenever the status goes from `OK` to `TRIGGERED` or from `TRIGGERED` to `OK`. The schedule settings affect how many notifications you will receive if the status remains `TRIGGERED` from one execution to the next. For details, see [Notification frequency](#notification-frequency).
6. In the **Template** drop-down, choose a template:

   - **Use default template**: Alert notification is a message with links to the Alert configuration screen and the Query screen.
   - **Use custom template**: Alert notification includes more specific information about the alert.
     1. A box displays, consisting of input fields for subject and body. Any static content is valid, and you can incorporate built-in template variables:

        - `ALERT_STATUS`: The evaluated alert status (string).
        - `ALERT_CONDITION`: The alert condition operator (string).
        - `ALERT_THRESHOLD`: The alert threshold (string or number).
        - `ALERT_COLUMN`: The alert column name (string).
        - `ALERT_NAME`: The alert name (string).
        - `ALERT_URL`: The alert page URL (string).
        - `QUERY_NAME`: The associated query name (string).
        - `QUERY_URL`: The associated query page URL (string).
        - `QUERY_RESULT_TABLE`: The query result HTML table (string). Results are limited to the first 100 rows. Only email notification destinations can render HTML.
        - `QUERY_RESULT_VALUE`: The query result value (string or number).
        - `QUERY_RESULT_ROWS`: The query result rows (value array).
        - `QUERY_RESULT_COLS`: The query result columns (string array).

        An example subject, for instance, could be: `Alert "{{ALERT_NAME}}" changed status to {{ALERT_STATUS}}`.
     2. You can use HTML to format messages in a custom template. Only email notification destinations can render HTML. The following tags and attributes are allowed in templates:

        - Tags: `<a>`, `<abbr>`, `<acronym>`, `<b>`, `<blockquote>`, `<body>`, `<br>`, `<code>`, `<div>`, `<em>`, `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5`>, `<h6`>, `<head`>, `<hr>`, `<html>`, `<i>`, `<li>`, `<ol>`, `<p>`, `<span>`, `<strong>`, `<table>`, `<tbody>`, `<td>`, `<th>`, `<tr>`, `<ul>`
        - Attributes: href (for `<a>`), title (for `<a>`, `<abbr>`, `<acronym>`)
     3. Click the **Preview** toggle button to preview the rendered result.

        Important

        The preview is useful for verifying that template variables are rendered correctly. It is not an accurate representation of the eventual notification content, as each notification destination can display notifications differently.
     4. Click the **Save Changes** button.
7. Click **Create Alert**.
8. Click **Add Schedule**.

   - Use the dropdown pickers to specify the frequency, period, starting time, and time zone. Optionally, select the **Show cron syntax** checkbox to edit the schedule in [Quartz Cron Syntax](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html).
   - Choose **More options** to show optional settings. You can also choose:
     - A name for the schedule.
     - A SQL warehouse to power the query. By default, the SQL warehouse used for ad hoc query execution is also used for a scheduled job. Use this optional setting to select a different warehouse to run the scheduled query.
9. Click the **Destinations** tab in the **Add schedule** dialog.

   ![Destinations tab in settings dialog](<../../_media/add_new_dest_598a22_011820.png>)

   - Use the drop-down to select an available [notification destination](<../../25_Administration/notification_destinations/_index.md>). Or, start typing a username to add individuals.

   Important

   If you skip this step you *will not* be notified when the alert is triggered.
10. Click **Create**. Your saved alert and notification details appear on the screen.

    ![Saved alert](<../../_media/saved_alert_eea43b_ccc80d.png>)
11. Share the schedule.

    - To the right of the listed schedule, choose the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Edit schedule permissions**.
    - Choose a user or group from the drop-down menu in the dialog.
    - Choose out of the following schedule permissions:
      - NO PERMISSIONS: No permissions have been granted. Users with no permissions cannot see that the schedule exists, even if they are subscribers or included in listed notification destinations.
      - CAN VIEW: Grants permission to view scheduled run results.
      - CAN MANAGE RUN: Grants permission to view scheduled run results.
      - CAN MANAGE: Grants permission to view, modify, and delete schedules. This permission is required in order to make changes to the run interval, update the subscriber list, and pause or unpause the schedule.
      - IS OWNER: Grants all permissions of CAN MANAGE. Additionally, the credentials of the schedule owner will be used to run dashboard queries. Only a workspace admin can change the owner.

    Important

    Permissions for alerts and schedules are separate. Grant access to users and groups in the notifications destinations list so they can view scheduled run results.
12. Share the alert.

    - Click ![Share Button](<../../_media/share_button_33a08f_d26667.png>) near the upper-right corner of the page.
    - Add users or groups who should have access to the alert.
    - Choose the appropriate permission level, then click **Add**.

Important

CAN MANAGE grants permission to view, modify, and delete schedules. This permission is required in order to make changes to the run interval, update the notification destination list, and pause or unpause the schedule.

For more information on alert permission levels, see [Alerts ACLs](<../../26_Security_compliance/access_control/_index.md>).
