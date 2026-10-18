---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals/03_Step_3_Grant_yourself_the_Service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal - Step 3: Grant yourself the Service Principal User role on the service principal

[← Step 2: Add the service principal to the Azure Databricks workspace](<02_Step_2_Add_the_service_principal_t.md>) · [Step 4 (optional): Configure Azure Data Lake Storage access for the service principal →](<04_Step_4_optional_Configure_Azure_Da.md>) · section 3/5 of [Run a job with a Microsoft Entra ID service principal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure a job to **Run as** the service principal, you must have the **Service Principal User** role on it. The creator of a service principal automatically gets the **Service Principal Manager** role, but the **Service Principal User** role does not transfer automatically, so you must grant it explicitly.

1. In the Azure Databricks workspace, click your username in the top bar and select **Settings**.
2. Click the **Identity and access** tab.
3. Next to **Service principals**, click **Manage**.
4. Click the service principal you added in [Step 2](#add-service-principal-to-workspace).
5. Click the **Permissions** tab.
6. Click **Grant access**.
7. Search for and select your user account.
8. Select **Service principal: User**.
9. Click **Save**.

For more information on service principal roles, see [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>).
