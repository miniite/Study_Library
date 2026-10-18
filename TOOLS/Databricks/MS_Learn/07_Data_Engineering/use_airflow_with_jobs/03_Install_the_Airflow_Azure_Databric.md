---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/03_Install_the_Airflow_Azure_Databric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Install the Airflow Azure Databricks integration locally

[← Airflow operators for Databricks](<02_Airflow_operators_for_Databricks.md>) · [Create an Azure Databricks personal access token for Airflow →](<04_Create_an_Azure_Databricks_persona.md>) · section 3/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To install Airflow and the Databricks provider locally for testing and development, use the following steps. For other Airflow installation options, including creating a production installation, see [installation](https://airflow.apache.org/docs/apache-airflow/stable/installation/index.html) in the Airflow documentation.

Open a terminal and run the following commands:

```bash
mkdir airflow
cd airflow
pipenv --python 3.8
pipenv shell
export AIRFLOW_HOME=$(pwd)
pipenv install apache-airflow
pipenv install apache-airflow-providers-databricks
mkdir dags
airflow db init
airflow users create --username admin --firstname <firstname> --lastname <lastname> --role Admin --email <email>
```

Replace `<firstname>`, `<lastname>`, and `<email>` with your username and email. You are prompted to enter a password for the admin user. Make sure to save this password because it is required to log in to the Airflow UI.

This script performs the following steps:

1. Creates a directory named `airflow` and changes into that directory.
2. Uses `pipenv` to create and spawn a Python virtual environment. Databricks recommends using a Python virtual environment to isolate package versions and code dependencies to that environment. This isolation helps reduce unexpected package version mismatches and code dependency collisions.
3. Initializes an environment variable named `AIRFLOW_HOME` set to the path of the `airflow` directory.
4. Installs Airflow and the Airflow Databricks provider packages.
5. Creates an `airflow/dags` directory. Airflow uses the `dags` directory to store DAG definitions.
6. Initializes a SQLite database that Airflow uses to track metadata. In a production Airflow deployment, you would configure Airflow with a standard database. The SQLite database and default configuration for your Airflow deployment are initialized in the `airflow` directory.
7. Creates an admin user for Airflow.

Tip

To confirm the installation of the Databricks provider, run the following command in the Airflow installation directory:

```bash
airflow providers list
```

## Start the Airflow web server and scheduler

The Airflow web server is required to view the Airflow UI. To start the web server, open a terminal in the Airflow installation directory and run the following commands:

Note

If the Airflow web server fails to start because of a port conflict, you can change the default port in the [Airflow configuration](https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html).

```bash
pipenv shell
export AIRFLOW_HOME=$(pwd)
airflow webserver
```

The scheduler is the Airflow component that schedules DAGs. To start the scheduler, open a new terminal in the Airflow installation directory and run the following commands:

```bash
pipenv shell
export AIRFLOW_HOME=$(pwd)
airflow scheduler
```

## Test the Airflow installation

To verify the Airflow installation, you can run one of the example DAGs included with Airflow:

1. In a browser window, open `http://localhost:8080/home`. Log in to the Airflow UI with the username and password you created when installing Airflow. The Airflow **DAGs** page appears.
2. Click the **Pause/Unpause DAG** toggle to unpause one of the example DAGs, for example, the `example_python_operator`.
3. Trigger the example DAG by clicking the **Trigger DAG** button.
4. Click the DAG name to view details, including the run status of the DAG.
