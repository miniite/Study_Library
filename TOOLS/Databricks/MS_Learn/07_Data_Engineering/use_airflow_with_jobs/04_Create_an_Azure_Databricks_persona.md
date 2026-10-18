---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/04_Create_an_Azure_Databricks_persona"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Create an Azure Databricks personal access token for Airflow

[← Install the Airflow Azure Databricks integration locally](<03_Install_the_Airflow_Azure_Databric.md>) · [Configure an Azure Databricks connection →](<05_Configure_an_Azure_Databricks_conn.md>) · section 4/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Airflow connects to Databricks using an Azure Databricks personal access token (PAT). To create a PAT, follow the steps in [Create personal access tokens for workspace users](<../../23_Developers/pat/_index.md>).

Note

As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

You can also authenticate to Azure Databricks using a Microsoft Entra ID token. See [Databricks Connection](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/connections/databricks.html) in the Airflow documentation.
