---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes/01_Create_a_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes - Create a schedule

[← overview](<_index.md>) · [Track the status of a refresh →](<02_Track_the_status_of_a_refresh.md>) · section 1/5 of [Schedule refreshes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure a [standalone pipeline](<../mv_st.md>) to refresh automatically based on a defined schedule, or to trigger when upstream data is changed. The following table shows the different options for scheduling refreshes.

| Method | Description | Example use case |
| --- | --- | --- |
| [Manual](#manual-refresh) | On-demand refresh using a SQL [`REFRESH`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full) statement, or through the workspace UI. | Development, testing, ad-hoc updates. |
| [`TRIGGER ON UPDATE`](#trigger-on-update) | Schedule the pipeline to automatically refresh when the upstream data changes. | Production workloads with data freshness SLAs or unpredictable refresh periods. |
| [`SCHEDULE`](#schedule-refresh) | Schedule the pipeline to refresh at defined time intervals. | Predictable, time-based refresh requirements. |
| [SQL task in a job](#sql-task) | Refresh is orchestrated through [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>). | Complex pipelines with cross-system dependencies. |

Even when you schedule refreshes, you can run a manual refresh at any time if you need updated data.

### Manual refresh

To manually refresh a pipeline, you can call a refresh from Databricks SQL, or use the workspace UI.

#### REFRESH statement

To refresh a pipeline using Databricks SQL:

1. In the ![Query editor icon.](<../../_media/queryeditoricon_7b1289_8a2828.svg>) **SQL Editor**, run the following statement:

   ```sql
   REFRESH MATERIALIZED VIEW <table-name>;
   ```

   For streaming tables, use `REFRESH STREAMING TABLE`.

For more information, see [REFRESH (MATERIALIZED VIEW or STREAMING TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full).

#### Workspace UI

To refresh a pipeline in the workspace UI:

1. In the Azure Databricks workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines**.
2. Select the pipeline you wish to refresh from the list.
3. Click the **Start** button.

As the pipeline refreshes, you see updates in the UI.

### Trigger on update

The `TRIGGER ON UPDATE` clause automatically refreshes a pipeline when upstream source data changes. This eliminates the need to coordinate schedules across pipelines. The dataset stays fresh without requiring the user to know when upstream jobs finish or maintain complex scheduling logic.

This is the recommended approach for production workloads, especially when upstream dependencies don't run on predictable schedules. After configuring trigger on update, the pipeline monitors its source tables and refreshes automatically when changes in any of the upstream sources are detected.

**Limitations**

- Upstream dependency limits: A pipeline can monitor a maximum of 10 upstream tables and 30 upstream views. For more dependencies, split the logic across multiple pipelines.
- Workspace limits: A maximum of 1,000 pipelines with `TRIGGER ON UPDATE` can exist per workspace. Contact Databricks support if more than 1,000 are needed.
- Minimum interval: The minimum trigger interval is 1 minute.

The following examples show how to set a trigger on update when defining a pipeline.

**Create a pipeline with trigger on update**

To create a pipeline that refreshes automatically when source data changes, include the `TRIGGER ON UPDATE` clause in the `CREATE` statement.

The following example creates a streaming table that reads customer orders and refreshes whenever the source `orders` table is updated:

```sql
CREATE OR REFRESH STREAMING TABLE catalog.schema.customer_orders
  TRIGGER ON UPDATE
AS SELECT
    o.customer_id,
    o.name,
    o.order_id
FROM catalog.schema.orders o;
```

**Throttle refresh frequency**

If upstream data refreshes frequently, use `AT MOST EVERY` to cap how often the view refreshes and limit compute costs. This is useful when source tables update frequently but downstream consumers don't need real-time data. The `INTERVAL` keyword is required before the time value.

The following example limits the streaming table to refresh at most every 5 minutes, even if source data changes more frequently:

```sql
CREATE OR REFRESH STREAMING TABLE catalog.schema.customer_orders
  TRIGGER ON UPDATE AT MOST EVERY INTERVAL 5 MINUTES
AS SELECT
    o.customer_id,
    o.name,
    o.order_id
FROM catalog.schema.orders o;
```

### Scheduled refresh

Refresh schedules can be defined directly in the pipeline definition to refresh the view at fixed time intervals. This approach is useful when the data update cadence is known and predictable refresh timing is desired.

When there is a refresh schedule, you can still run a manual refresh at any time if you want updated data.

Databricks supports two scheduling syntaxes: `SCHEDULE EVERY` for simple intervals and `SCHEDULE CRON` for precise scheduling. The `SCHEDULE` and `SCHEDULE REFRESH` keywords are semantically equivalent.

For details about the syntax and use of the `SCHEDULE` clause, see [CREATE STREAMING TABLE SCHEDULE clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table#schedule), or [CREATE MATERIALIZED VIEW SCHEDULE clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view#schedule).

When a schedule is created, a new Databricks job is automatically configured to process the update.

To view the schedule, do one of the following:

- Run the `DESCRIBE EXTENDED` statement from the SQL editor in the Azure Databricks UI. See [DESCRIBE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table).
- Use Catalog Explorer to view the dataset. The schedule is listed on the **Overview** tab, under **Refresh status**. See [What is Catalog Explorer?](<../../06_Data_guides/catalog_explorer.md>).

The following examples show how to create a materialized view with a schedule:

**Schedule every time interval**

This example schedules a refresh every hour. The `EVERY` clause supports hour, day, and week intervals. For sub-hourly intervals, use `SCHEDULE CRON` instead.

```sql
CREATE OR REPLACE MATERIALIZED VIEW catalog.schema.hourly_metrics
  SCHEDULE EVERY 1 HOUR
AS SELECT
    date_trunc('hour', event_time) AS hour,
    count(*) AS events
FROM catalog.schema.raw_events
GROUP BY 1;
```

**Schedule using cron**

This example schedules a refresh every 15 minutes, at the quarter hour of the UTC time zone:

```sql
CREATE OR REPLACE MATERIALIZED VIEW catalog.schema.regular_metrics
  SCHEDULE CRON '0 */15 * * * ?' AT TIME ZONE 'UTC'
AS SELECT
    date_trunc('minute', event_time) AS minute,
    count(*) AS events
FROM catalog.schema.raw_events
WHERE event_time > current_timestamp() - INTERVAL 1 HOUR
GROUP BY 1;
```

### SQL task in a job

Pipeline refreshes can be orchestrated through Lakeflow Jobs by creating SQL tasks that include `REFRESH` commands. This approach integrates pipeline refreshes into existing orchestration using jobs.

There are two ways to create a job for refreshing streaming tables:

- **From the SQL Editor**: Write the `REFRESH` command and click the **Schedule** button to create a job directly from the query.
- **From the Jobs UI**: Create a new job, add a SQL task type, and attach a SQL Query or notebook with the `REFRESH` command.

The following example shows the SQL statement within a SQL task that refreshes a streaming table:

```sql
REFRESH STREAMING TABLE catalog.schema.sales;
```

Note

For standalone materialized views and streaming tables, orchestrating a refresh through a job doesn't run them continuously. Each job run performs a single triggered refresh. Continuous execution through a job applies only to Lakeflow pipelines. See [Run a continuous pipeline with a continuous job](<../../07_Data_Engineering/pipeline_mode.md#continuous-with-jobs>).

This approach is appropriate when:

- Complex multi-step pipelines have dependencies across systems.
- Integration with existing job orchestration is required.
- Job-level alerting and monitoring is needed.

SQL tasks use both the SQL warehouse attached to the job and the serverless compute that executes the refresh. If using streaming table definition-based scheduling meets the requirements, switching to `TRIGGER ON UPDATE` or `SCHEDULE` can simplify the workflow.

## Add a schedule to an existing pipeline

To set the schedule after creation, use the `ALTER STREAMING TABLE` or `ALTER MATERIALIZED VIEW` statement. For example:

```sql
-- Alters the schedule to refresh the streaming table when its upstream
-- data gets updated.
ALTER STREAMING TABLE sales
  ADD TRIGGER ON UPDATE;
```

## Modify an existing schedule or trigger

If a pipeline already has a schedule or trigger associated, use `ALTER SCHEDULE` or `ALTER TRIGGER ON UPDATE` to change the refresh configuration. This applies whether changing from one schedule to another, one trigger to another, or switching between a schedule and a trigger.

The following example changes an existing schedule to refresh every 5 minutes. Because the `EVERY` clause does not support minute intervals, use a `CRON` expression for sub-hourly schedules:

```sql
ALTER STREAMING TABLE catalog.schema.my_table
  ALTER SCHEDULE CRON '0 */5 * * * ?';
```

### Drop a schedule or trigger

To remove a schedule, use `ALTER ... DROP`:

```sql
ALTER STREAMING TABLE catalog.schema.my_table
  DROP SCHEDULE;
```
