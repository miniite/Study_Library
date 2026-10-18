---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/marketplace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Databricks Marketplace?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/marketplace/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks Marketplace to provide and consume shared data securely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/](https://learn.microsoft.com/en-us/azure/databricks/marketplace/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Marketplace is an open exchange where data providers, software vendors, and technology partners publish offerings that Databricks customers can discover, evaluate, and connect with directly from their workspace. Listings include datasets, AI models, notebooks, apps, and Model Context Protocol (MCP) servers. This gives customers a single catalog for finding data, software, and AI capabilities across the Databricks partner ecosystem. Marketplace uses [OpenSharing](<opensharing/_index.md>) for secure data exchange and includes Partner Connect integrations that provide pre-configured connections to select Databricks technology partners.

![Marketplace home page](<../_media/marketplace_home_d26175_da0ef0.png>)

## What kinds of data assets are shared on Databricks Marketplace?

Marketplace assets include datasets, Databricks notebooks, machine learning (AI) models, and Model Context Protocol (MCP) servers. Datasets are typically made available as catalogs of tabular data, although non-tabular data, in the form of Azure Databricks [volumes](<../06_Data_guides/volumes/_index.md>), is also supported. MCP servers provide tools and APIs that agents can use to interact with external systems.

## What is Databricks Partner Connect?

Partner Connect lets you create trial accounts with select Azure Databricks technology partners and connect your Azure Databricks workspace to partner solutions from the Azure Databricks UI. This allows you to try partner solutions using your data in the Databricks lakehouse, then adopt the solutions that best meet your business needs.

Partner Connect provides a simpler alternative to manual partner connections by provisioning the required Azure Databricks resources on your behalf, then passing resource details to the partner. See [What is Databricks Partner Connect?](<../24_Technology_partners/partner_connect.md>).

## How do consumers get access to data in Databricks Marketplace?

To find a data product you want on the Databricks Marketplace, simply browse or search provider listings.

You can browse:

- The [Open Marketplace](https://marketplace.databricks.com), which does not require access to a Databricks workspace.
- The Databricks Marketplace on your Databricks workspace. Just click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.

To request access to data products in the Marketplace, you must use the Marketplace on a Databricks workspace. You do not need a Databricks workspace to access and work with data once it is shared, although using a Databricks workspace with Unity Catalog enabled lets you take advantage of the deep integration of Unity Catalog with OpenSharing.

Some data products are available to everyone in the *public marketplace*, and others are available as part of a *private exchange*, in which a provider shares their listings only with member consumers. Whether public or private, some data products are available instantly, as soon as you request them and agree to the terms. Others might require provider approval and transaction completion using provider interfaces. In either case, the OpenSharing protocol that powers the Marketplace ensures that you can access shared data securely.

### Get started accessing data products

To learn how to get started as a data consumer:

- Using a Databricks workspace that is enabled for Unity Catalog, see [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<get_started_consumer/_index.md>).
- Using third-party platforms like Power BI, pandas, or Apache Spark, along with Databricks workspaces that are not enabled for Unity Catalog, see [Access data products in Databricks Marketplace using external platforms](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer-open).

To install and use MCP servers for agent development, see [Get access to external MCP servers](<get_started_consumer/_index.md>).

## How do providers list data products in Databricks Marketplace?

Databricks Marketplace gives data providers a secure platform for sharing data products that data scientists and analysts can use to help their organizations succeed. Databricks Marketplace uses OpenSharing to provide security and control over your shared data. You can share public data, free sample data, and commercialized data offerings. You can share data products in public listings or as part of private exchanges that you create, making listings discoverable only by member consumers. In addition to datasets, you can also share Databricks notebooks, machine learning models, and MCP servers to demonstrate use cases and provide tools that help customers succeed with agents.

### Get started listing data products

To list your data products on Databricks Marketplace, you must:

- Have a Databricks account and premium workspace that is enabled for Unity Catalog. You do not need to enable all of your workspaces for Unity Catalog. You can create one specifically for managing Marketplace listings.
- Apply to be a provider through the [Databricks Data Partner Program](https://www.databricks.com/company/partners/data-partner-program). Alternatively, if you only want to share data through [private exchanges](<private_exchange.md>), you can use the self-service signup flow in the provider console. See [Sign up to be a Databricks Marketplace provider](<become_provider/_index.md>).
- Review the [Marketplace provider policies](<provider_policies.md>).

To learn how to get started, see [Become a Databricks Marketplace provider](<become_provider/_index.md>).

To learn how to create MCP server listings, see [MCP server listing fields](<create_listing/_index.md>).

## Databricks Marketplace Universal Commit Drawdown program

Azure Databricks users can use up to 10% of their [Universal Commits](https://www.databricks.com/legal/additional-billing-and-commitment-terms) to purchase eligible third-party partner products through the Databricks Marketplace. To learn more, see the [invoice submission guide](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/marketplace-purchase-partner-products.pdf).

## View a demo

This video introduces Databricks Marketplace, shows how consumers access listings, and demonstrates how providers create them.
