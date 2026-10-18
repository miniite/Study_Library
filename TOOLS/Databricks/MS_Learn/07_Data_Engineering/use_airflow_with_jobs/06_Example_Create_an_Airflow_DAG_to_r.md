---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/06_Example_Create_an_Airflow_DAG_to_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Example: Create an Airflow DAG to run an Azure Databricks job

[← Configure an Azure Databricks connection](<05_Configure_an_Azure_Databricks_conn.md>) · [overview ↑](<_index.md>) · section 6/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example demonstrates how to create a simple Airflow deployment that runs on your local machine and deploys an example DAG to trigger runs in Azure Databricks. In this example, you will:

1. Create a new notebook and add code to print a greeting based on a configured parameter.
2. Create an Azure Databricks job with a single task that runs the notebook.
3. Configure an Airflow connection to your Azure Databricks workspace.
4. Create an Airflow DAG to trigger the notebook job. You define the DAG in a Python script using `DatabricksRunNowOperator`.
5. Use the Airflow UI to trigger the DAG and view the run status.

### Create a notebook

This example uses a notebook containing two cells:

- The first cell contains a [Databricks Utilities text widget](<../../23_Developers/databricks_utils/_index.md>) defining a variable named `greeting` set to the default value `world`.
- The second cell prints the value of the `greeting` variable prefixed by `hello`.

To create the notebook:

1. Go to your Azure Databricks workspace, click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar, and select **Notebook**.
2. Give your notebook a name, such as **Hello Airflow**, and make sure the default language is set to **Python**.
3. Copy the following Python code and paste it into the first cell of the notebook.

   ```python
   dbutils.widgets.text("greeting", "world", "Greeting")
   greeting = dbutils.widgets.get("greeting")
   ```
4. Add a new cell below the first cell and copy and paste the following Python code into the new cell:

   ```python
   print("hello {}".format(greeting))
   ```

### Create a job

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**.
3. Click the **Notebook** tile to configure the first task. If the **Notebook** tile is not available, click **Add another task type** and search for **Notebook**.
4. Optionally, replace the name of the job, which defaults to **`New Job <date-time>`**, with your job name.
5. In **Task name**, enter a name for the task, for example `greeting-task`.
6. In the **Source** drop-down menu, select **Workspace**.
7. Click the **Path** text box and use the file browser to find the notebook you created, click the notebook name, and click **Confirm**.
8. Click **Add** under **Parameters**. In the **Key** field, enter `greeting`. In the **Value** field, enter `Airflow user`.
9. Click **Save task**.

In the **Job details** panel, copy the **Job ID** value. This value is required to trigger the job from Airflow.

### Run the job

To test your new job in the Lakeflow Jobs UI, click ![Run Now Button](<../../_media/run_now_button_175dbb_5eeac8.png>) in the upper right corner. When the run completes, you can verify the output by viewing the [job run details](<../monitor/_index.md>).

### Create a new Airflow DAG

You define an Airflow DAG in a Python file. To create a DAG to trigger the example notebook job:

1. In a text editor or IDE, create a new file named `databricks_dag.py` with the following contents:

   ```python
   from airflow import DAG
   from airflow.providers.databricks.operators.databricks import DatabricksRunNowOperator
   from airflow.utils.dates import days_ago

   default_args = {
     'owner': 'airflow'
   }

   with DAG('databricks_dag',
     start_date = days_ago(2),
     schedule_interval = None,
     default_args = default_args
     ) as dag:

     opr_run_now = DatabricksRunNowOperator(
       task_id = 'run_now',
       databricks_conn_id = 'databricks_default',
       job_id = JOB_ID
     )
   ```

   Replace `JOB_ID` with the value of the job ID saved earlier.
2. Save the file in the `airflow/dags` directory. Airflow automatically reads and installs DAG files stored in `airflow/dags/`.

### Install and verify the DAG in Airflow

To trigger and verify the DAG in the Airflow UI:

1. In a browser window, open `http://localhost:8080/home`. The Airflow **DAGs** screen appears.
2. Locate `databricks_dag` and click the **Pause/Unpause DAG** toggle to unpause the DAG.
3. Trigger the DAG by clicking the **Trigger DAG** button.
4. Click a run in the **Runs** column to view the status and details of the run.
