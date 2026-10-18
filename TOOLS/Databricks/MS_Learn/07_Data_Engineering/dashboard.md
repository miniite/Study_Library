---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dashboard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dashboard)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a dashboard task in a Lakeflow Job to refresh a published Azure Databricks dashboard as part of a workflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dashboard](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dashboard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use a dashboard task to refresh results on a published Azure Databricks dashboard as part of a job.

## Requirements

- The dashboard must be published and accessible to the user configuring the job.
- You must have at least CAN VIEW access to the dashboard you want to deploy.

## Configure a dashboard task

Note

The jobs UI displays options dynamically based on other configured settings.

To begin the flow to configure a `Dashboard` task:

1. Go to the **Tasks** tab in the Jobs UI. For general instructions, see [Create or configure a task](<configure_task/_index.md>).
2. Enter a **Task name**.
3. In the **Type** drop-down menu, select `Dashboard`.
4. In the **Dashboard** drop-down menu, select the dashboard that you want to update.
5. (Optional) Select the SQL warehouse used to refresh the dashboard. If not specified, the task uses the dashboard's default warehouse.

   Note

   You must use a serverless or pro SQL warehouse for dashboard tasks.
6. In the **Subscribers** drop-down, select the users and notification destinations to receive email updates when the dashboard is refreshed. This list is separate from any subscribers configured through the Dashboards UI or API.
7. (Optional) To pre-apply filter values when the dashboard refreshes, configure **Dashboard filters**:

   1. Click **Add filter**.
   2. In the **Filter** drop-down, select a global or page-level filter widget from the dashboard.
   3. Enter a value for the filter.
   4. Repeat for each additional filter you want to set.

   Note

   Dataset parameters can't be set directly in the task. To use a dataset parameter, first attach it to a dashboard filter widget on the dashboard canvas, then set that filter's value here.

   If a dashboard filter's **URL Identifier** matches a job-level parameter key, the task automatically applies that parameter's value to the filter. See [Parameterize jobs](<parameters_60d125.md>).
8. (Optional) To control what subscribers receive, configure **Attachments**:

   - **Include pages**: Select which dashboard pages to include in the PDF attachment. Pages are attached in the selected order. If you don't select any pages, only the first page is included. You can select up to 15 pages. Global filter pages aren't available for selection.
   - **Include data**: Select the widgets whose underlying data you want to attach as separate files, then choose an export format: CSV, TSV, or Excel. You can attach data from up to 5 widgets. To also attach the dashboard's applied filter values as a separate file, select **Current filter selections**. You must select at least one widget before you can include the filter values.

   Attachments work the same way as data attachments in dashboard schedules and subscriptions. For supported widgets, applied filters, and the size limits that apply, see [Data attachments](<../16_Business_intelligence/schedule_subscribe/_index.md>).
9. (Optional) To configure **Duration threshold**, **Notifications**, or **Retries**, see  [Advanced task settings](<configure_task/_index.md>).
10. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Dashboard execution and access

Dashboard permissions and caching behavior depend on how the dashboard is published:

- For dashboards published with shared data permissions, viewers access data and compute according to the dashboard publisher's credentials.
- For dashboards published without shared data permissions, the identity defined in the job's **Run as** setting is used to refresh the dashboard. The **Run as** setting defaults to the job owner. To change the **Run as** identity, see [Configure the Run as user for job runs](<privileges_e21d18/_index.md>). Viewers use their own data and compute permissions to view the dashboard output and can't view refreshed results generated by the **Run as** identity.

Note

Dashboards with shared data permissions are always updated using the publisher's credentials. You can't use the **Run as** setting in the Jobs UI to change the **Run as** identity.

To learn more about publish settings for dashboards, see [Publish a dashboard](<../16_Business_intelligence/share/_index.md>). To learn more about caching behavior for each access type, see [Dataset optimization and caching](<../16_Business_intelligence/caching.md>).

## Additional resources

- [Dashboard task](<../23_Developers/job_task_types.md#dashboard-task>): Define a dashboard task as code with Declarative Automation Bundles.
- [Publish a dashboard](<../16_Business_intelligence/share/_index.md>): Publish the dashboard.
- [Parameterize jobs](<parameters_60d125.md>): Pass parameters to the task.
