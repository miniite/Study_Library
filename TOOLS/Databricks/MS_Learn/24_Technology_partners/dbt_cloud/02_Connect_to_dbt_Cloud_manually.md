---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud/02_Connect_to_dbt_Cloud_manually"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud - Connect to dbt Cloud manually

[← Connect to dbt Cloud using Partner Connect](<01_Connect_to_dbt_Cloud_using_Partner.md>) · [Tutorial - Step 1: Create and run models →](<03_Tutorial_Step_1_Create_and_run_mod.md>) · section 2/9 of [Connect to dbt Cloud](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to connect an Azure Databricks cluster or a Databricks SQL warehouse in your Azure Databricks workspace to dbt Cloud.

Important

Databricks recommends connecting to a SQL warehouse. If you don't have the Databricks SQL access entitlement, or if you want to run Python models, you can connect to a cluster instead.

### Requirements

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

- To connect dbt Cloud to data managed by Unity Catalog, dbt version 1.1 or above.

  The steps in this article create a new environment that uses the latest dbt version. For information about upgrading the dbt version for an existing environment, see [Upgrading to the latest version of dbt in Cloud](https://docs.getdbt.com/docs/dbt-versions/upgrade-core-in-cloud#upgrading-to-the-latest-version-of-dbt-in-cloud) in the dbt documentation.

### Step 1: Sign up for dbt Cloud

Go to [dbt Cloud - Signup](https://www.getdbt.com/signup/) and enter your email, name, and company information. Create a password and click **Create my account**.

### Step 2: Create a dbt project

In this step, you create a dbt *project*, which contains a connection to an Azure Databricks cluster or a SQL warehouse, a repository that contains your source code, and one or more environments (such as testing and production environments).

1. [Sign in to dbt Cloud](https://cloud.getdbt.com/login/).
2. Click the settings icon, and then click **Account Settings**.
3. Click **New Project**.
4. For **Name**, enter a unique name for your project, and then click **Continue**.
5. Select an Azure Databricks compute connection from the **Choose a connection** drop-down menu or create a new connection:

   1. Click **Add new connection**.

      The **Add new connection** wizard opens in a new tab.
   2. Click **Databricks**, and then click **Next**.

      Note

      Databricks recommends using `dbt-databricks`, which supports Unity Catalog, instead of `dbt-spark`. By default, new projects use `dbt-databricks`. To migrate an existing project to `dbt-databricks`, see [Migrating from dbt-spark to dbt-databricks](https://docs.getdbt.com/guides/migration/tools/migrating-from-spark-to-databricks) in the dbt documentation.
   3. Under **Settings**, for **Server Hostname**, enter the server hostname value from the requirements.
   4. For **HTTP Path**, enter the HTTP path value from the requirements.
   5. If your workspace is Unity Catalog-enabled, under **Optional Settings**, enter the name of the catalog for dbt to use.
   6. Click **Save**.
   7. Return to the **New project** wizard and select the connection you just created from the **Connection** drop-down menu.
6. Under **Development Credentials**, for **Token**, enter the personal access token or Microsoft Entra ID token from the requirements.
7. For **Schema**, enter the name of the schema where you want dbt to create the tables and views.
8. Click **Test Connection**.
9. If the test completes successfully, click **Save**.

For more information, see [Connecting to Databricks ODBC](https://docs.getdbt.com/docs/dbt-cloud/cloud-configuring-dbt-cloud/connecting-your-database#connecting-to-databricks) on the dbt website.

Tip

To view or change the settings for this project, or to delete the project altogether, click the settings icon, click **Account Settings > Projects**, and click the name of the project. To change the settings, click **Edit**. To delete the project, click **Edit > Delete Project**.

To view or change your Azure Databricks personal access token value for this project, click the “person” icon, click **Profile > Credentials**, and click the name of the project. To make a change, click **Edit**.

After you connect to an Azure Databricks cluster or a Databricks SQL warehouse, follow the on-screen instructions to **Setup a Repository**, and then click **Continue**.

After you set up the repository, follow the on-screen instructions to invite users and then click **Complete**. Or click **Skip & Complete**.
