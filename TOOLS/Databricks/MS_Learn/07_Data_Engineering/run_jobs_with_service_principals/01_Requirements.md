---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_jobs_with_service_principals/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a job with a Microsoft Entra ID service principal - Requirements

[← overview](<_index.md>) · [Step 2: Add the service principal to the Azure Databricks workspace →](<02_Step_2_Add_the_service_principal_t.md>) · section 1/5 of [Run a job with a Microsoft Entra ID service principal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure Lakeflow Jobs to run as a Microsoft Entra ID service principal using the Run As feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/run-jobs-with-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need the following for this tutorial:

- A user account with the [permissions required to register an application](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal#permissions-required-for-registering-an-app) in your Microsoft Entra ID tenant.
- Workspace admin or [account admin](<../../25_Administration/users_groups/_index.md>) privileges in the Azure Databricks workspace where you'll run jobs (required to add a service principal to the workspace).
- The **Service Principal User** role on the service principal you use as **Run as**. If you create a new service principal in this tutorial, [Step 3](#grant-sp-user-role) walks you through granting this role to yourself. If you're using an existing service principal you don't manage, ask a user with the **Service Principal Manager** access to grant you this role. See [Configure the Run as user for job runs](<../privileges_e21d18/_index.md>) and [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>).
- The **Service Principal Manager** role on the service principal. The creator of a service principal automatically has this role. See [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>).

## Step 1: Create a service principal in Microsoft Entra ID

A service principal is the identity of a Microsoft Entra ID application. To create the service principal that runs jobs:

1. In the Azure portal, select **Microsoft Entra ID > App Registrations > New Registration**. Enter a name for the application and click **Register**.
2. Go to **Overview** and note the **Application (client) ID** and **Directory (tenant) ID**.

If your job needs to authenticate to other Azure resources (for example, to read from Azure Data Lake Storage) using the service principal's credentials, also generate a client secret:

1. Go to **Certificates and secrets**, click **New client secret**, and generate a new client secret. Copy and save the secret in a secure place.
