---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/replit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/replit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Replit to Databricks

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/replit)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect a Replit-hosted app to your Databricks workspace to query data using OAuth machine-to-machine authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/replit](https://learn.microsoft.com/en-us/azure/databricks/integrations/replit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Replit](https://replit.com/) is an AI-powered development platform where you build and deploy applications using natural language prompts. With the Azure Databricks integration, Replit-hosted apps can query data stored in your Azure Databricks lakehouse.

For example, you can build forecasting dashboards or analytics apps backed by lakehouse data.

## Prerequisites

Before you configure the integration, you need the following:

- A Databricks [service principal](<../25_Administration/manage_service_principals/_index.md>) with access to your workspace.
- An [OAuth secret](<../23_Developers/oauth_m2m/_index.md>) for the service principal. Save the **client ID** and **secret**. The secret is shown only once.
- An existing [SQL warehouse](<../18_Compute/create/_index.md>) in your workspace. The service principal must have **Can Manage** access to the SQL warehouse.
- A [Replit](https://replit.com/) account.

## Step 1: Get the Azure Databricks connection details

To connect from Replit, you need the following values from your Azure Databricks workspace:

- **Server hostname** and **HTTP path** of your SQL warehouse. See [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- **Client ID**: The application ID of your service principal. This is the same value as the client ID displayed when you generated the OAuth secret.
- **Client secret**: The OAuth secret you generated for the service principal.

## Step 2: Configure the connection in Replit

To connect your Replit app to Azure Databricks, see [Create the Databricks connector in Replit](https://docs.replit.com/connectors/warehouses/databricks#step-3-create-the-databricks-connector-in-replit) in the Replit documentation.

## Step 3: Build your app

After you configure the connection, use the Replit Agent to build an app that queries your Azure Databricks data. Select the **Databricks App** template, then describe the app you want to build in natural language. See [Build with Agent](https://docs.replit.com/connectors/warehouses/databricks#step-4-build-with-agent) in the Replit documentation.

## Additional resources

- [Replit Databricks connector](https://docs.replit.com/connectors/warehouses/databricks)
- [Service principals](<../25_Administration/service_principals.md>)
- [Authorize service principal access to Azure Databricks with OAuth](<../23_Developers/oauth_m2m/_index.md>)
