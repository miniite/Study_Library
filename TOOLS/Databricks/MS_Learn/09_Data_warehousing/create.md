---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/create"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an alert

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/create)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a Databricks SQL alert, review its evaluation details, and customize advanced settings and notification templates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/create](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page walks you through creating a Databricks SQL alert end-to-end. It covers the alert editor, the create-alert tutorial, how to review evaluation details, and the advanced settings and notification templates you can configure.

## Explore the alert editor

The steps in this section walk you through how to create the alert shown in the following image. Use the labels and explanations to understand each component.

![The create alert UI is shown with numbered labels that identify different parts.](<../_media/create_alert_ui_fe14fa_beb803.png>)

1. **Query editor**: Write and test the query that you want to alert on.
2. **Compute**: Choose the SQL warehouse that runs the alert query. The status indicator shows whether the selected warehouse is running. For warehouse sizing recommendations and behavior at scheduled run time, see [Choose a SQL warehouse for an alert](<compute_33be0a.md>).
3. **Schedule**: Set a periodic schedule for the alert to run.
4. **Share**: Set permissions that define how others in your workspace can work with your alert.
5. **Condition**: Select the value threshold that should trigger an alert notification. You can run the query to test the condition from this section.
6. **Notifications**: Indicate which users or notification destinations should be alerted when the threshold value falls outside of the expected range. Optionally, set a notification frequency to repeat notifications until the alert returns to `OK`.
7. **Advanced**: Use advanced settings to alert on special values and conditions.

Important

Alerts do not support queries with [parameters](<query_parameters.md>).

## Create an alert

Use the following steps to create an alert:

1. Click ![Alerts Icon](<../_media/alerts_icon_0bd986_b59768.png>) **Alerts** in the sidebar and click **Create Alert**.
2. Copy and paste the following query in the query editor. Click **Run all (1000)**. To learn more about working with the SQL editor, see [Databricks SQL editor](<sql_editor.md>).

   ```sql
   SELECT
     to_date(tpep_pickup_datetime) as date,
     SUM(fare_amount) as amount
   FROM
     `samples`.`nyctaxi`.`trips`
   GROUP BY
     ALL
   ORDER BY
     1 DESC
   ```
3. Click the compute selector, and then click a warehouse from the list to specify which compute resource runs the alert.

   ![The compute selector](<../_media/compute_selector_0a2109_515a1c.png>)
4. In the **Condition** field, set the conditions that should trigger the alert.

   ![Condition field with applied settings as in the following text.](<../_media/condition_b3c1a8_4a9ce3.png>)

   Apply the following settings as shown:

   - Select **Sum** as the data value to check. You can set an alert condition on the first value of a column in the query result, or you can select to set an aggregation across all rows of a single column, such as SUM or AVERAGE.
   - Select **amount** as the column to check.
   - Select **>** (greater than) as the logical operator to apply.
   - Set the threshold value to **`Static value`** 4000. **Static value** is selected by default. Enter 4000 into the value field.
5. Click **Test condition** to preview the alert and test whether the alert would trigger with the current data. The provided settings should trigger the alert. You can change the threshold value to test further.
6. In the **Notifications** section, search for your username and click it when it appears.
7. Click ![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) the calendar icon to open the **Edit schedule** dialog. Use the drop-down menus to set the alert so that it runs **Every 5** **minutes** from **0 minutes past the hour**. Click **Save**.
   Optionally, select the **Show cron syntax** checkbox to edit the schedule in [Quartz Cron Syntax](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html).
8. Click **View alert**.

Your alert is saved and runs on the schedule you provided. The data used in this example is static, so if your **Test condition** returned as **Triggered**, it triggers again the next time it runs. You receive an email notification as an alert. If the **Test condition** returned **OK**, no notification is sent.

## Review alert details

A page opens to show your alert details. The page also shows an alert history with evaluation details. Click the **Run now** button to run the alert query immediately and return the result on this page.

Click **Edit** in the upper right corner of the page to continue editing the alert.

## Workspace active run limits

Alert runs are subject to a workspace-level active run limit. Each workspace has a default limit of 250 simultaneous active alert runs. When all run slots are in use and a scheduled alert fires, the alert run is skipped and the alert does not evaluate.

If you suspect alerts are being skipped, check the evaluation history for gaps at the scheduled time. The most common pattern is that all affected alerts share the same schedule and a manual **Run now** succeeds because it runs outside the concurrency spike.

### Avoid hitting the active run limit

To reduce simultaneous demand on run slots, stagger alert schedules so they do not all fire at the same time. For example, instead of scheduling all alerts at `01:30`, schedule them at `01:30`, `01:32`, `01:34`, and so on.

### Request a quota increase

If your workspace consistently reaches the active run limit, contact [Databricks Support](https://www.databricks.com/support) to request an increase to your workspace's maximum active runs quota. Provide the workspace ID, the approximate time window when runs were skipped, and the total number of alerts affected.

## Advanced settings

Click **Advanced settings** to apply the following settings:

- **Notify on OK**: Send a notification when the alert returns as `OK`.
- **Empty result state**: Set a special status to return when the query returns no results.
- **Template**: Configure the notification template. See [Notification templates](#notification-templates).

Workspace admins can set up new notification destinations. See [Manage notification destinations](<../25_Administration/notification_destinations/_index.md>).

For the JSON body that an alert sends to a webhook notification destination, see [SQL alert webhook payload](<webhook_payload.md>).

### Notification templates

Notifications use the default template unless you customize them. To customize the subject and body, select **Customize template**. Two editors are available: the standard editor and the Markdown editor. Click the tabs below to compare them.

#### Standard editor

In the standard editor, reference variables in the subject and body with `{{VARIABLE_NAME}}`. The following variables are supported:

- `ALERT_STATUS`: The evaluated alert status (string).
- `ALERT_CONDITION`: The alert condition operator (string).
- `ALERT_THRESHOLD`: The alert threshold (string or number).
- `ALERT_COLUMN`: The alert column name (string).
- `ALERT_NAME`: The alert name (string).
- `ALERT_URL`: The alert page URL (string).
- `QUERY_RESULT_TABLE`: The query result HTML table (string). Results are limited to the first 100 rows. Only email notification destinations can render HTML.
- `QUERY_RESULT_VALUE`: The query result value (string or number).
- `QUERY_RESULT_ROWS`: The query result rows (value array).
- `QUERY_RESULT_COLS`: The query result columns (string array).

For example: `Alert "{{ALERT_NAME}}" changed status to {{ALERT_STATUS}}`.

The standard editor also supports HTML for formatting. Only email notification destinations can render HTML. The following HTML tags are allowed: `<a>`, `<b>`, `<blockquote>`, `<br>`, `<code>`, `<del>`, `<div>`, `<em>`, `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>`, `<hr>`, `<i>`, `<img>`, `<li>`, `<ol>`, `<p>`, `<pre>`, `<span>`, `<table>`, `<thead>`, `<tbody>`, `<td>`, `<th>`, `<tr>`, `<u>`, `<ul>`.

The following attributes are allowed on the listed tags:

| **Attribute** | **Supported tags** |
| --- | --- |
| `href` | `<a>` |
| `title` | `<img>` |
| `target` | `<a>` |
| `alt` | `<img>` |
| `src` | `<img>` |
| `start` | `<b>`, `<blockquote>`, `<code>`, `<del>`, `<em>`, `<hr>`, `<i>`, `<pre>`, `<u>` |

Click the **Preview** toggle button to preview the rendered result.

Important

The preview is useful for verifying that template variables are rendered correctly. It is not an accurate representation of the eventual notification content, because each notification destination can display notifications differently.

#### Markdown editor

Turn **Markdown Editor** on to write the body using Markdown. The Markdown editor has a formatting toolbar and a rendered preview.

In the Markdown editor, reference variables with `@VARIABLE_NAME`. Type `@` in the body to open the variable picker. The Markdown editor supports `ALERT_NAME`, `ALERT_STATUS`, `ALERT_CONDITION`, `ALERT_THRESHOLD`, `ALERT_COLUMN`, `ALERT_URL`, and `QUERY_RESULT_TABLE`.
