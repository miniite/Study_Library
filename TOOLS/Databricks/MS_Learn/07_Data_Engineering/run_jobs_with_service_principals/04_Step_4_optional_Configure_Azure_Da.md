---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals/04_Step_4_optional_Configure_Azure_Da"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal - Step 4 (optional): Configure Azure Data Lake Storage access for the service principal

[← Step 3: Grant yourself the Service Principal User role on the service principal](<03_Step_3_Grant_yourself_the_Service.md>) · [Step 5: Create the job →](<05_Step_5_Create_the_job.md>) · section 4/5 of [Run a job with a Microsoft Entra ID service principal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your job needs to read from or write to Azure Data Lake Storage using the service principal's credentials, configure a secret scope to securely hold the service principal's client secret, and add Spark configuration to the job cluster so it can authenticate to storage.

If your job doesn't need Azure Data Lake Storage access via the service principal, skip to [Step 5](#create-job).

### Create an Azure Key Vault-backed secret scope in Azure Databricks

[Manage secret scopes](<../../26_Security_compliance/secrets/_index.md>) provide secure storage and management of secrets. You can store the service principal's client secret in either a Azure Databricks-backed scope or an [Azure Key Vault-backed scope](<../../26_Security_compliance/secrets/_index.md>). These instructions describe the Azure Key Vault-backed option:

1. Create an Azure Key Vault instance in the Azure portal:

   1. In the Azure portal, select **Key Vaults > + Add** and give the Key Vault a name.
   2. Click **Review + create**.
   3. After validation completes, click **Create**.
   4. Open the new Key Vault and go to the **Properties** page.
   5. Copy and save the **Vault URI** and **Resource ID**.

      ![Azure Key Vault properties](<../../_media/jobs_tutorial_akv_properties_56b0cf_b781a5.png>)
2. Create the Azure Databricks secret scope backed by the Azure Key Vault instance:

   1. Go to the Azure Databricks **Create Secret Scope** page at `https://<per-workspace-url>/#secrets/createScope`. Replace `<per-workspace-url>` with the unique [per-workspace URL](<../../05_Workspace_UI/per_workspace_urls.md>) for your Azure Databricks workspace.
   2. Enter a **Scope Name**.
   3. Enter the **Vault URI** and **Resource ID** values for the Azure Key Vault you created.
   4. Click **Create**.

      ![Create secret scope](<../../_media/jobs_tutorial_create_scope_afdcd7_5c8b02.png>)

### Save the client secret in Azure Key Vault

1. In the Azure portal, go to the **Key vaults** service.
2. Select the Key Vault you created.
3. Under **Settings > Secrets**, click **Generate/Import**.
4. Select the **Manual** upload option and enter the client secret in the **Value** field.

   ![Create secret](<../../_media/jobs_tutorial_create_secret_89b6f5_f445ff.png>)
5. Click **Create**.

### Grant the service principal read access to the secret scope

Open a terminal and use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) to run the following command:

```bash
databricks secrets put-acl <scope-name> <application-id> READ
```

- Replace `<scope-name>` with the name of the Azure Databricks secret scope that contains the client secret.
- Replace `<application-id>` with the **Application (client) ID** for the Microsoft Entra ID application registration.
