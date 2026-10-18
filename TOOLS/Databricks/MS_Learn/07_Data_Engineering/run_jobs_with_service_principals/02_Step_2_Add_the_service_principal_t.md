---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals/02_Step_2_Add_the_service_principal_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal - Step 2: Add the service principal to the Azure Databricks workspace

[← Requirements](<01_Requirements.md>) · [Step 3: Grant yourself the Service Principal User role on the service principal →](<03_Step_3_Grant_yourself_the_Service.md>) · section 2/5 of [Run a job with a Microsoft Entra ID service principal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add the service principal to your workspace using the workspace administrator settings page or the account console. The following steps use the workspace administrator settings path:

1. As a workspace administrator, log in to the Azure Databricks workspace.
2. Click your username in the top bar and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Click **Add service principal**.
6. Click **Add new**.
7. For **Management**, select **Microsoft Entra ID managed**, and paste the **Application (client) ID** from [Step 1](#create-aad-service-principal).
8. Enter a name for the service principal (for example, `test-sp`).
9. Click **Add**.

For other ways to add a service principal, including the account console flow and the automatic identity management option, see  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>).

After you add the service principal to the workspace, give it the entitlements it needs to run jobs (for example, **Allow unrestricted cluster creation** or **Allow cluster creation**) on the same **Service principals** page.
