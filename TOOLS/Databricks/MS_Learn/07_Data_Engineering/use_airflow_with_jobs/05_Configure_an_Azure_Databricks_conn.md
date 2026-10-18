---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/05_Configure_an_Azure_Databricks_conn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Configure an Azure Databricks connection

[← Create an Azure Databricks personal access token for Airflow](<04_Create_an_Azure_Databricks_persona.md>) · [Example: Create an Airflow DAG to run an Azure Databricks job →](<06_Example_Create_an_Airflow_DAG_to_r.md>) · section 5/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your Airflow installation contains a default connection for Azure Databricks. To update the connection to connect to your workspace using the personal access token you created above:

1. In a browser window, open `http://localhost:8080/connection/list/`. If prompted to sign in, enter your admin username and password.
2. Under **Conn ID**, locate **databricks\_default** and click the **Edit record** button.
3. Replace the value in the **Host** field with the [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>) of your Azure Databricks deployment, for example, `https://adb-123456789.cloud.databricks.com`.
4. In the **Password** field, enter your Azure Databricks personal access token.
5. Click **Save**.

If you are using a Microsoft Entra ID token, see [Databricks Connection](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/connections/databricks.html) in the Airflow documentation for information on configuring authentication.
