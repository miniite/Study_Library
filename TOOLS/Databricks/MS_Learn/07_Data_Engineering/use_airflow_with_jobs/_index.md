---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Apache Airflow to orchestrate data pipelines with Azure Databricks through the open source Databricks provider. Install and configure Airflow locally, then deploy and run a Azure Databricks job from an Airflow DAG.

Note

The Apache Airflow support described on this page uses several open source packages. This includes the Databricks provider for Airflow (including the Databricks Airflow operators). These packages are not directly supported by Databricks. For information about the Databricks provider for Airflow, see [apache-airflow-providers-databricks](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/index.html) on Apache.org.

## Sections (read in order)

1. [Job orchestration in a data pipeline](<01_Job_orchestration_in_a_data_pipeli.md>)
2. [Airflow operators for Databricks](<02_Airflow_operators_for_Databricks.md>)
3. [Install the Airflow Azure Databricks integration locally](<03_Install_the_Airflow_Azure_Databric.md>)
4. [Create an Azure Databricks personal access token for Airflow](<04_Create_an_Azure_Databricks_persona.md>)
5. [Configure an Azure Databricks connection](<05_Configure_an_Azure_Databricks_conn.md>)
6. [Example: Create an Airflow DAG to run an Azure Databricks job](<06_Example_Create_an_Airflow_DAG_to_r.md>)
