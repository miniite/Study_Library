---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/02_Airflow_operators_for_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Airflow operators for Databricks

[← Job orchestration in a data pipeline](<01_Job_orchestration_in_a_data_pipeli.md>) · [Install the Airflow Azure Databricks integration locally →](<03_Install_the_Airflow_Azure_Databric.md>) · section 2/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An Airflow DAG is composed of tasks, where each task runs an Airflow [Operator](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/operators.html). Airflow operators supporting the integration to Databricks are implemented in the [Databricks provider](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/connections/databricks.html).

The Databricks provider includes operators to run a number of tasks against an Azure Databricks workspace, including [importing data into a table](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks_sql/index.html#airflow.providers.databricks.operators.databricks_sql.DatabricksCopyIntoOperator), [running SQL queries](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks_sql/index.html#airflow.providers.databricks.operators.databricks_sql.DatabricksSqlOperator), and working with [Databricks Git folders](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks_repos/index.html).

The Databricks provider implements two operators for triggering jobs:

- The [DatabricksRunNowOperator](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks/index.html#airflow.providers.databricks.operators.databricks.DatabricksRunNowOperator) requires an existing Azure Databricks job and uses the [POST /api/2.1/jobs/run-now](https://docs.databricks.com/api/workspace/jobs/runnow) API request to trigger a run. Databricks recommends using the `DatabricksRunNowOperator` because it reduces duplication of job definitions, and job runs triggered with this operator can be found in the [Jobs UI](<../monitor/_index.md>).
- The [DatabricksSubmitRunOperator](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks/index.html#airflow.providers.databricks.operators.databricks.DatabricksSubmitRunOperator) does not require a job to exist in Azure Databricks and uses the [POST /api/2.1/jobs/runs/submit](https://docs.databricks.com/api/workspace/jobs/submit) API request to submit the job specification and trigger a run.

To create a new Azure Databricks job or reset an existing job, the Databricks provider implements the [DatabricksCreateJobsOperator](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/_api/airflow/providers/databricks/operators/databricks/index.html#airflow.providers.databricks.operators.databricks.DatabricksCreateJobsOperator). The `DatabricksCreateJobsOperator` uses the [POST /api/2.1/jobs/create](https://docs.databricks.com/api/workspace/jobs/create) and [POST /api/2.1/jobs/reset](https://docs.databricks.com/api/workspace/jobs/reset) API requests. You can use the `DatabricksCreateJobsOperator` with the `DatabricksRunNowOperator` to create and run a job.

Note

Using the Databricks operators to trigger a job requires providing credentials in the Databricks connection configuration. See [Create an Azure Databricks personal access token for Airflow](#create-token).

The Databricks Airflow operators write the job run page URL to the Airflow logs every `polling_period_seconds` (the default is 30 seconds). For more information, see the [apache-airflow-providers-databricks](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/index.html) package page on the Airflow website.
