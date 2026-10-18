---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Jobs provide a non-interactive way to run applications in an Azure Databricks cluster, for example, an ETL job or data analysis task that runs on a scheduled basis. Typically, these jobs run as the user who created them, but there are some limitations:

- Creating and running jobs is dependent on the user having appropriate permissions.
- The user might be removed from the Azure Databricks workspace, causing the job to fail.

To address these limitations, configure your job to **Run as** a Microsoft Entra ID service principal, a service identity associated with an application rather than a specific user. The job runs with the service principal's identity and permissions, regardless of who triggers it. See [Configure the Run as user for job runs](<../privileges_e21d18/_index.md>) for more on the **Run as** setting.

For example, when service principals control access to data stored in an Azure Data Lake Storage account, configure a job to **Run as** a service principal with access to that storage account so it can read and write the data without depending on any individual user's permissions.

This tutorial walks you through how to configure a job to **Run as** a Microsoft Entra ID service principal:

1. Create a service principal in Microsoft Entra ID.
2. Add the service principal to the Azure Databricks workspace.
3. Grant yourself the **Service Principal User** role on the service principal.
4. (Optional) Configure Azure Data Lake Storage access for the service principal using a secret scope.
5. Create the job and configure it to **Run as** the service principal.
6. Test the job.

If you don't have an Azure subscription, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

Note

You cannot use a cluster with credential passthrough enabled to run a job as a service principal. If your job requires a service principal to access Azure storage, see [Supported credential types and secret storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage#connect-using-credentials).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Add the service principal to the Azure Databricks workspace](<02_Step_2_Add_the_service_principal_t.md>)
3. [Step 3: Grant yourself the Service Principal User role on the service principal](<03_Step_3_Grant_yourself_the_Service.md>)
4. [Step 4 (optional): Configure Azure Data Lake Storage access for the service principal](<04_Step_4_optional_Configure_Azure_Da.md>)
5. [Step 5: Create the job](<05_Step_5_Create_the_job.md>)
