---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/lovable"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/lovable"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Lovable to Databricks

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/lovable)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect a Lovable-hosted app to your Databricks workspace to query data using OAuth machine-to-machine authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/lovable](https://learn.microsoft.com/en-us/azure/databricks/integrations/lovable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Lovable](https://lovable.dev/) is a no-code application platform that lets teams build and deploy apps without writing code. With the Azure Databricks integration, Lovable-hosted apps can query data stored in your Azure Databricks lakehouse using the Databricks REST API and OAuth machine-to-machine (M2M) authentication.

For example, you can build forecasting dashboards or reporting apps backed by lakehouse data.

## Prerequisites

Before you configure the integration, you need the following:

- A Databricks workspace. See [Create a workspace](<../25_Administration/workspace.md>).
- A Databricks [service principal](<../25_Administration/manage_service_principals/_index.md>) with access to the workspace.
- An [OAuth secret](<../23_Developers/oauth_m2m/_index.md>) for the service principal. Save the **client ID** and **secret**. The secret is shown only once.
- An existing [SQL warehouse](<../18_Compute/create/_index.md>) in your workspace. The service principal must have access to the SQL warehouse.
- A [Lovable](https://lovable.dev/) account.

## Step 1: Get the Azure Databricks connection details

To connect from Lovable, you need the following values from your Azure Databricks workspace:

- **Workspace URL**: The URL of your Azure Databricks workspace, such as `https://dbc-1234567890123456.cloud.databricks.com`. See [Get identifiers for workspace objects](<../05_Workspace_UI/workspace_details.md>).
- **Client ID**: The application ID of your service principal. This is the same value as the client ID displayed when you generated the OAuth secret.
- **Client secret**: The OAuth secret you generated for the service principal.

## Step 2: Configure the connection in Lovable

To connect your Lovable app to Azure Databricks, see [Connect your app to Databricks](https://docs.lovable.dev/integrations/databricks) in the Lovable documentation.

Lovable stores these credentials as encrypted environment variables and passes them to your app at runtime.

## Step 3: Query Azure Databricks data

After you configure the connection, create a Lovable app that queries Azure Databricks data. When you describe the app you want to build, the Lovable agent automatically discovers available SQL warehouses and uses the Databricks REST API to run SQL queries.

## Additional resources

- [Lovable integrations overview](https://docs.lovable.dev/integrations/introduction)
- [Service principals](<../25_Administration/service_principals.md>)
- [Authorize service principal access to Azure Databricks with OAuth](<../23_Developers/oauth_m2m/_index.md>)
- [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)
