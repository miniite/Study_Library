---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/uc_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/uc-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Power BI connection in Unity Catalog for orchestration

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/uc-connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a Power BI connection in Unity Catalog to store Entra credentials and orchestrate publishing to Power BI with a Power BI task in an Azure Databricks job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/uc-connect](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/uc-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a connection to Power BI in Unity Catalog to orchestrate publishing to Power BI with a [Power BI task (Public Preview)](<../07_Data_Engineering/powerbi/_index.md>). The connection stores your Entra credentials, which the Power BI task uses to authenticate.

When you create a Power BI connection in Unity Catalog, Azure Databricks uses this connection to automatically write new semantic models, update existing semantic models, and read existing semantic models in your Power BI workspaces.

Note

You must have the `CREATE CONNECTION` privilege in Unity Catalog to create the Power BI connection. If someone else creates the connection, you must have the `USE CONNECTION` privilege to use the connection in a Power BI task.

If you want to use Power BI Desktop or the Power BI service instead, see:

- [Connect Power BI Desktop to Azure Databricks](<desktop/_index.md>)
- [Publish to the Power BI service from Azure Databricks](<service/_index.md>)

## Step 1: Prepare your credentials

Prepare credentials for authentication to Power BI. You can use **Service credential**, **OAuth Machine to Machine**, or **OAuth** (user to machine) authentication methods.

To create a **Service credential**, see [Create service credentials](<../06_Data_guides/service_credentials.md>).

- You must have `CREATE CONNECTION` privilege on the service credential.
- You must add the access connector for the service credential to the Power BI workspace to which you are connecting.
- Service principal access must be enabled in the Power BI admin portal. See [Enable service principals](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-service-principal#enable-service-principals).

To prepare **OAuth (Machine to Machine)** credentials:

1. Create an Azure service principal or use an existing one. To create a new Azure service principal from the Azure portal, see [Register a Microsoft Entra app and create a service principal](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal).
2. Add the service principal to the Power BI workspace that you are publishing to, with the **Member** or **Admin** role.
3. Enable the service principal in the Power BI admin portal. See [Enable service principals](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-service-principal#enable-service-principals).
4. Generate a client secret, and save both the client ID and client secret of the principal for use in the next step.
5. Save the authorization endpoint for use in the next step. The authorization endpoint is in the form: `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/authorize`.

To prepare **OAuth** (user to machine) credentials:

1. Get your authorization endpoint for use in the next step. The authorization endpoint is in the form: `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/authorize`. If the Power BI workspace is in your home workspace, use `common` as the `{tenant_id}`.
2. When creating the connection in the next step, you are prompted to login to your Microsoft account and consent to the Databricks Dataset Publishing Integration Entra App. This Entra app is provided by Azure Databricks and used to access your Power BI workspace on your behalf to read workspace information and create and update semantic models. The specific permissions that are granted are `Content.Create`, `Dataset.ReadWrite.All`, and `Workspace.Read.All`.

## Step 2: Create the connection

1. Sign in to your Databricks workspace and click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open Catalog Explorer.
2. Click **Create**, and then **Create a connection**.
3. On the **Connections basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Power BI**.
5. For **Auth type**, select **Service credential**, **OAuth Machine to Machine** or **OAuth** (user to machine), based on the credentials you prepared previously.
6. Click **Next**.
7. In **Step 2** of the **Set up connection** wizard, you are prompted for the credential information you prepared.
8. Click **Create connection**.

This connection can now be used when configuring a Power BI task. If you would like to allow other users to access this connection, grant the `USE CONNECTION` privilege to those users.

## Next steps

Create a [Power BI task for jobs](<../07_Data_Engineering/powerbi/_index.md>)
