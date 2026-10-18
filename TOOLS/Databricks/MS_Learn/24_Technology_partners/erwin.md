---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/erwin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/erwin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to erwin Data Modeler by Quest

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/erwin)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to erwin Data Modeler from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/erwin](https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/erwin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

erwin Data Modeler by Quest allows you to find, visualize, design, deploy, and standardize high-quality enterprise data assets.

You can connect erwin Data Modeler to an Azure Databricks cluster or SQL warehouse (formerly SQL endpoint).

## Requirements

Before you connect to erwin Data Modeler, you need the following:

- erwin Data Modeler version 12.1 SP1 or above. See the [erwin Data Modeler installation guide](https://bookshelf.erwin.com/bookshelf/public_html/12.1/Content/Installation/Installation/erwin_Install/Installation%20Guide.html) on the erwin website.
- An Azure Databricks personal access token.

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Connect to erwin Data Modeler using Partner Connect

To connect to erwin Data Modeler using Partner Connect, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the **erwin** tile.
4. In the **Connect to partner** dialog, for **Compute**, select the Azure Databricks compute resource that you want to use.
5. Click **Download connection file**.
6. Open the downloaded connection file, which starts erwin Data Modeler.
7. On the **Connection** page of the **Reverse Engineering Wizard**, enter your authentication credentials:

   For **User Name**, enter `token`. For **Password**, enter the personal access token from the requirements.
8. Click **Connect**.
9. Starting with step 7, follow [Select the Reverse Engineering Options](https://bookshelf.erwin.com/bookshelf/public_html/12.5/Content/User%20Guides/erwin%20Help/set_options_for_reverse_engineer.html) in the erwin Data Modeler documentation to create a model from your Azure Databricks data.

## Connect to erwin Data Modeler manually

To connect to erwin Data Modeler manually and create a model from your Azure Databricks data, follow [Select the Reverse Engineering Options](https://bookshelf.erwin.com/bookshelf/public_html/12.5/Content/User%20Guides/erwin%20Help/set_options_for_reverse_engineer.html) in the erwin Data Modeler documentation.

In the **Connection** page of the **Reverse Engineering Wizard**, specify the following:

- The values described in the *Connection* section of [Reverse Engineering Options for Databricks](https://bookshelf.erwin.com/bookshelf/public_html/12.5/Content/User%20Guides/erwin%20Help/Reverse_Engineering_Options_Databricks.html).
- The personal access token from the requirements.

## Additional resources

- [erwin Data Modeler](https://www.erwin.com/products/erwin-data-modeler/)
- [erwin Data Modeler documentation](https://bookshelf.erwin.com/bookshelf/public_html/12.5/Content/User%20Guides/erwin%20Help/Online%20Help.html)
- [erwin Data Modeler Support](https://support.quest.com/erwin-data-modeler/12.1)
