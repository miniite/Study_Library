---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals/05_Step_5_Create_the_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal - Step 5: Create the job

[← Step 4 (optional): Configure Azure Data Lake Storage access for the service principal](<04_Step_4_optional_Configure_Azure_Da.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run a job with a Microsoft Entra ID service principal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You're now ready to create a job. You'll use a [notebook](<../../20_Notebooks/notebooks_manage.md>) created in the Azure Databricks UI.

1. Go to your Azure Databricks landing page and select **New > Notebook**. Give your notebook a name and select **SQL** as the default language.
2. Enter `SELECT 1` in the first cell of the notebook. This is a simple command that just displays 1 if it succeeds. If you have granted your service principal access to particular files or paths in Azure Data Lake Storage, you can read from those paths instead.
3. In the workspace sidebar, click ![Lakeflow Jobs icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs and Pipelines**.
4. Click **Create**, then **Job**.
5. Click the **Notebook** tile to configure the first task. If the **Notebook** tile is not available, click **Add another task type** and search for **Notebook**.
6. Enter a **Task name**.
7. Select the notebook you just created for the **Path** field.

If you completed the optional [Step 4](#configure-adls-access) and need cluster configuration for Azure Data Lake Storage OAuth access, click **Edit** next to the cluster, click **Advanced Options**, and on the **Spark** tab enter the following Spark Config:

```ini
fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net OAuth
fs.azure.account.oauth.provider.type.<storage-account>.dfs.core.windows.net org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider
fs.azure.account.oauth2.client.id.<storage-account>.dfs.core.windows.net <application-id>
fs.azure.account.oauth2.client.secret.<storage-account>.dfs.core.windows.net {{secrets/<secret-scope-name>/<secret-name>}}
fs.azure.account.oauth2.client.endpoint.<storage-account>.dfs.core.windows.net https://login.microsoftonline.com/<directory-id>/oauth2/token
```

- Replace `<storage-account>` with the name of the storage account containing your data.
- Replace `<secret-scope-name>` with the name of the Azure Databricks secret scope that contains the client secret.
- Replace `<application-id>` with the **Application (client) ID** for the Microsoft Entra ID application registration.
- Replace `<secret-name>` with the name associated with the client secret value in the secret scope.
- Replace `<directory-id>` with the **Directory (tenant) ID** for the Microsoft Entra ID application registration.

Click **Save task**.

## Step 6: Configure the job to Run as the service principal

A job's **Run as** setting controls the identity that the job runs as. By default, this is the job's creator. To configure the job to **Run as** the service principal:

1. In the workspace sidebar, click ![Lakeflow Jobs icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs and Pipelines**, and click the job you created.
2. In the **Job details** side pane, click the pencil icon next to the **Run as** field.
3. Search for and select the service principal you added in [Step 2](#add-service-principal-to-workspace).
4. Click **Save**.

For more information on the **Run as** setting and how it interacts with Unity Catalog permissions and SQL task identities, see [Manage identities, permissions, and privileges for Lakeflow Jobs](<../privileges_e21d18/_index.md>).

## Step 7: Test the job

You run jobs configured with **Run as** the same way you run jobs as a user, either through the UI, API, or CLI. To test the job using the Azure Databricks UI:

1. Go to **Jobs & Pipelines** in the Azure Databricks UI and select the job.
2. Click **Run now**.

You see a status of *Succeeded* for the job if everything runs correctly. The job runs with the service principal's identity, regardless of who clicks **Run now**. Select the job to verify the output:

![Job output](<../../_media/jobs_tutorial_test_job_results_3e5c95_03c6ca.png>)

## Additional resources

- [Lakeflow Jobs](<../jobs.md>)
- [Manage identities, permissions, and privileges for Lakeflow Jobs](<../privileges_e21d18/_index.md>)
- [Service principals](<../../25_Administration/service_principals.md>)
- [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>)
