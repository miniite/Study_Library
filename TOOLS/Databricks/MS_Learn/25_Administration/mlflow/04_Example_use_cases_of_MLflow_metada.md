---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mlflow/04_Example_use_cases_of_MLflow_metada"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow system tables reference - Example use cases of MLflow metadata

[← Sharing access with users](<03_Sharing_access_with_users.md>) · [overview ↑](<_index.md>) · section 4/4 of [MLflow system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn to use the MLflow system tables to query experiment run metadata in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections give examples of how you can use the MLflow system tables to answer questions about your MLflow experiments and runs.

### Configure a SQL alert for low experiment reliability

Using [Databricks SQL alerts](<../../09_Data_warehousing/alerts.md>), you can schedule a regularly recurring query and be notified if certain constraints are no longer met.

This example creates an alert that examines the most frequently run experiments within your workspace to determine whether they are experiencing low reliability and may need special attention. The query uses the `runs_latest` table to calculate the runs per experiment that are marked as finished, divided by the total number of runs.

Note

You can also use [legacy alerts](<../../09_Data_warehousing/legacy/_index.md>).

1. Click ![Alerts Icon](<../../_media/alerts_icon_0bd986_b59768.png>) Alerts in the sidebar and click **Create Alert**.
2. Copy and paste the following query in the query editor.

   ```sql
    SELECT
      experiment_id,
      AVG(CASE WHEN status = 'FINISHED' THEN 1.0 ELSE 0.0 END) AS success_ratio,
      COUNT(status) AS run_count
    FROM system.mlflow.runs_latest
    WHERE status IS NOT NULL
    GROUP BY experiment_id
    ORDER BY run_count DESC
    LIMIT 20;
   ```
3. In the **Condition** field, set the conditions to `MIN success_ratio < 0.9`. This will trigger the alert if any of the top 20 experiments (by number of runs) has a success ratio less than 90%.

Additionally, you can test the condition, set a schedule, and configure notifications. For more information on configuring the alert, see [setting up a SQL alert](<../../09_Data_warehousing/alerts.md>). Below is an example configuration using the query.

![SQL alert configuration](<../../_media/sql_alert_63776f_fcd5fb.png>)

### Sample queries

You can use the following sample queries to get information about MLflow activity in your account using [Databricks SQL](<../../09_Data_warehousing/sql.md>). You can also leverage tools like Python notebooks with Spark.

#### Get run information from `runs_latest`

```sql
SELECT
  run_name,
  date(start_time) AS start_date,
  status,
  TIMESTAMPDIFF(MINUTE, start_time, end_time) AS run_length_minutes
FROM system.mlflow.runs_latest
WHERE
  experiment_id = :experiment_id
  AND run_id = :run_id
LIMIT 1
```

This returns information about the given run:

![Query results run information](<../../_media/query_run_info_b2706a_7a8887.png>)

#### Get experiment and run information from `experiments_latest` and `runs_latest`

```sql
SELECT
  runs.run_name,
  experiments.name,
  date(runs.start_time) AS start_date,
  runs.status,
  TIMESTAMPDIFF(MINUTE, runs.start_time, runs.end_time) AS run_length_minutes
FROM system.mlflow.runs_latest runs
  JOIN system.mlflow.experiments_latest experiments ON runs.experiment_id = experiments.experiment_id
  WHERE
    runs.experiment_id = :experiment_id
    AND runs.run_id = :run_id
LIMIT 1
```

#### Get summary statistics for a given run from `run_metrics_history`

```sql
SELECT
  metric_name,
  count(metric_time) AS num_data_points,
  ROUND(avg(metric_value), 1) AS avg,
  ROUND(max(metric_value), 1) AS max,
  ROUND(min(metric_value), 1) AS min,
  ROUND(PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY metric_value), 1) AS pct_25,
  ROUND(PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY metric_value), 1) AS median,
  ROUND(PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY metric_value), 1) AS pct_75
FROM
  system.mlflow.run_metrics_history
WHERE
  run_id = :run_id
GROUP BY
  metric_name, run_id
LIMIT 100
```

This returns a summary of the metrics for the given `run_id`:

![Query results run summary metrics](<../../_media/query_run_metrics_a33c55_839f82.png>)

### Dashboards for experiments and runs

You can build [dashboards](<../../16_Business_intelligence/dashboards.md>) on top of MLflow system tables data to analyze your MLflow experiments and runs from the entire workspace.

For more details, see [Build dashboards with MLflow metadata in system tables](<../../15_Machine_learning/build_dashboards.md>)
