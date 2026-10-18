---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/hex"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/hex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Hex

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/hex)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Hex, a platform for collaborative data science and analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/hex](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/hex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hex is a modern data workspace. It makes it easy to connect to data, analyze it in collaborative SQL and Python-powered notebooks, and share work as interactive data apps and stories. Hex has three major elements:

- Logic View, a notebook-based interface where you can develop your analysis.
- App Builder, an integrated interface builder, where you can arrange elements from the Logic View into an interactive app.
- Share, where you can invite stakeholders, customers, and team members to collaborate on and interact with your analysis.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) with Hex.

Note

Hex does not integrate with Azure Databricks clusters.

## Connect to Hex using Partner Connect

To connect your Azure Databricks workspace to Hex using Partner Connect, see [Connect to BI partners using Partner Connect](<bi.md>).

## Connect to Hex manually

This section describes how to connect an existing SQL warehouse to Hex manually.

### Requirements

Before you integrate with Hex manually, you must have the following:

- A Databricks SQL [warehouse](<../18_Compute/sql_warehouse.md>) in your Azure Databricks workspace.
- The **JDBC URL** value for your SQL warehouse. To get this value, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks personal access token or Microsoft Entra ID token.

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Hex manually, do the following:

1. [Create a new Hex account](https://app.hex.tech/signup), or [sign in to your existing Hex account](https://app.hex.tech/login).
2. On the **Projects** page, click **New project**.
3. In the **New Project** dialog, enter a name for the project, and then click **Create project**.
4. In the sidebar, click the database (**Data sources**) icon.
5. Within **Data Connections**, click the **Databricks** icon.
6. In the **Add a data connection to Databricks** dialog, enter a name for the connection.
7. For **JDBC URL**, enter the **JDBC URL** value for your SQL warehouse.
8. For **Access Token**, enter the Azure Databricks personal access token or Microsoft Entra ID token.
9. Click **Create connection**.

## Additional resources

Explore one or more of the following resources on the [Hex website](https://hex.tech):

- [What is Hex?](https://learn.hex.tech/docs)
- [Hex documentation](https://learn.hex.tech/docs)
- [Tutorials](https://learn.hex.tech/tutorials)
- [Introduction to projects](https://learn.hex.tech/tutorials/quickstart/hex-basics#1--intro-to-projects-)
- [Support](mailto:hello@hex.tech)
