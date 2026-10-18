---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/data_sharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-sharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data and AI assets securely

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-sharing/)

<!-- explainer:start -->
> **From Microsoft Learn** - Share data and AI assets securely outside your organization on Azure Databricks: OpenSharing for direct sharing, Marketplace for data products, and Clean Rooms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-sharing/](https://learn.microsoft.com/en-us/azure/databricks/data-sharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides tools to share data and AI assets securely with users outside of your organization or on different metastores within your account. Each feature serves different use cases:

- OpenSharing for direct data sharing
- Marketplace for open data product distribution
- Clean Rooms for privacy-preserving collaboration

## OpenSharing

OpenSharing enables you to share data and AI assets with users outside of your organization, regardless of whether they use Azure Databricks. Share tabular and non-tabular data, AI models, views, filtered data, and notebooks using open protocols.

| Topic | Description |
| --- | --- |
| [OpenSharing overview](<opensharing/_index.md>) | Learn about OpenSharing capabilities and use cases. |
| [Set up OpenSharing for your account](<set_up.md>) | Configure Azure Databricks as a provider to start sharing data with external users. |
| [Databricks-to-Databricks sharing](<share_data_databricks.md>) | Share data between Azure Databricks accounts using secure, native integration. |
| [Databricks-to-Open sharing](<share_data_open.md>) | Share data with users who don't use Azure Databricks using open OpenSharing protocols. |
| [Create and manage shares](<create_share/_index.md>) | Create shares to organize and control access to your data assets. |
| [Access data shared with you](<recipient/_index.md>) | Access and query data that has been shared with your account as a recipient. |
| [Use the SAP BDC connector for Azure Databricks](<sap_bdc.md>) | Create a connection with SAP Business Data Cloud (BDC) to share data between SAP BDC and Azure Databricks. |

## Marketplace

Marketplace is an open forum for exchanging data products. Share and discover datasets, notebooks, Solution Accelerators, and machine learning models.

| Topic | Description |
| --- | --- |
| [Databricks Marketplace overview](<marketplace.md>) | Learn about Marketplace capabilities and how to get started as a consumer or provider. |
| [List data products (provider)](<become_provider/_index.md>) | Publish your data products to Marketplace for others to discover and use. |
| [Manage listings (provider)](<manage_listings.md>) | Update and maintain your Marketplace listings. |
| [Create private exchanges (provider)](<private_exchange.md>) | Set up private exchanges to share data products with specific organizations. |
| [Request and access data products (consumer)](<get_started_consumer/_index.md>) | Discover and access data products using Unity Catalog. |
| [Manage requests and installed products (consumer)](<manage_requests_consumer.md>) | Track and manage your data product requests and installations. |

## Clean Rooms

Clean Rooms provides a secure, privacy-protecting environment where multiple parties can collaborate on sensitive data without direct access to each other's underlying data.

| Topic | Description |
| --- | --- |
| [Clean Rooms overview](<clean_rooms/_index.md>) | Learn about Clean Rooms capabilities and collaboration workflows. |
| [Create clean rooms](<create_clean_room/_index.md>) | Set up a clean room and invite collaborators to work with your data. |
| [Work with output tables](<output_tables/_index.md>) | Manage and access the results of clean room analyses. |
| [Manage clean rooms](<manage_clean_room/_index.md>) | Learn how to update, monitor, and delete clean rooms. |
| [Work with clean rooms as a collaborator](<clean_room_collaborator.md>) | Accept invitations and collaborate in clean rooms created by other organizations. |
