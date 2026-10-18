---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_requests_provider"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage requests for your data product in Databricks Marketplace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-provider)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage and monitor consumer requests for your data product in Databricks Marketplace. This article is intended for data providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-provider](https://learn.microsoft.com/en-us/azure/databricks/marketplace/manage-requests-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to manage and monitor consumer requests for your data product in Databricks Marketplace. This article is intended for data providers.

There are two types of Databricks Marketplace listings:

- Listings that are instantly available and free of charge.
- Listings that require your approval because they involve a commercial transaction or require customization (such as a specific geography or demographic sample set, for example).

## Manage instantly available listings

You don't need to do anything to let a Databricks Marketplace consumer get access to the data you've shared in your instantly available listings.

To monitor the consumers (recipients, in OpenSharing terminology) who are using your instantly available listings, you can use the OpenSharing interfaces. As long as you know the name of the share, you can view all of the recipients who have accessed that share. See [View the recipients who have permissions on a share](<manage_share/_index.md>).

You can also use OpenSharing interfaces to revoke a consumer's access to shared data. See [Revoke recipient access to a share](<grant_access.md#revoke>).

## Manage requests that require your approval

To manage requests that require your approval, use the **Consumer requests** tab in the **Provider console**.

**Permissions required:** [Marketplace admin role](<become_provider/_index.md>). To fulfill a request, you must have the `CREATE RECIPIENT` and `USE RECIPIENT` privileges. See [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

To manage a new request:

1. Log into your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. On the upper-right corner of the Marketplace page, click **Provider console**.
4. The most recent new requests are listed on the **Overview** tab. To see all requests, go to the **Consumer requests** tab.

   **New requests** are listed before **All other requests**, which includes those that are fulfilled, pending, or denied.

   **Client type** can be **Databricks** (Databricks-to-Databricks sharing) or **Open client** ([Databricks-to-external-platform using a credential file](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer-open)).
5. Click the **Review** button on the request row.
6. Review the requester details.
7. Select an action:

   - **Mark as pending** if your communications with the consumer are still ongoing and any required commercial transactions are incomplete.
   - **Fulfill** if your communication with the consumer and all transactions are complete and you are ready to share the data product. You must **Select a share**, and that share must already be created. See [Create shares for OpenSharing](<create_share/_index.md>). When you add a share and mark the request fulfilled:
     - If the consumer is on a Unity Catalog-enabled Databricks workspace, they gain access to that share as a catalog in their Databricks workspace in near-real time.
     - If the consumer is not on a Unity Catalog-enabled Databricks workspace, a credential file is generated and made available for them to download. See [Access data products in Databricks Marketplace using external platforms](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer-open).
   - **Deny** if you will not share a data product with the consumer. Optionally, you can select a **Reason for denial**. Select **Other** to enter a free-form reason.
8. Click **Update request**.

To manage pending, fulfilled, or denied requests, scroll down to the **All other requests** list. You can view requester details and advance pending requests to another state. You cannot change the status of fulfilled or denied requests.

## Monitor listing usage metrics using dashboards

You can use the Provider Analytics Dashboard to monitor consumer usage metrics.

![Provider Analytics Dashboard screenshot](<../_media/provider_analytics_dashboard_afb00d_565f4a.png>)

Standard widgets show:

- Listing events (views, requests, and installs) by day over a specified period.
- Seven-day over seven-day trends of views, requests, and installs.
- All listings installed over a specified period, with consumer email address and company.
- Conversions from view to request to install over a specified period
- Conversion rates by listing.

The dashboard pulls data from the Marketplace system tables. You must enable system tables for your workspace in order to use the dashboard. See [Marketplace system tables reference](<../25_Administration/marketplace.md>).

### Requirements

To view and work with the dashboard, you must have:

- The `USE SCHEMA` privilege on the `system.marketplace` schema.
- Access to a compute resource that supports dashboards (compute with standard or dedicated access mode, or a SQL warehouse).

### Generate the dashboard in your workspace for the first time

To make the dashboard available in your workspace for the first time, you must open it from the Provider console. In addition to the requirements listed above, you must have the [Marketplace admin role](<become_provider/_index.md>).

1. In your Azure Databricks workspace, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. On the upper-right corner of the Marketplace page, click **Provider console**.
3. Click the **View Analytics** button.
4. Attach the dashboard to a compute resource that supports dashboards.

For more information about working with dashboards, see [Dashboards](<../16_Business_intelligence/dashboards.md>).

### Access the dashboard

Once the dashboard is available in your workspace, you can access it from the Provider console or the Dashboards page:

- To access the dashboard from the **Provider console** (see navigation in the previous section), click the **View Analytics** button.
- To access the dashboard on the **Dashboards** page, go to the sidebar in your workspace and click ![Dashboards Icon](<../_media/dashboards_icon_fd6c9c_22cb8b.png>) **Dashboards**. Search for and select Provider Analytics Dashboard.

### Edit the dashboard

You can edit the dashboard as needed. However, Databricks can update the dashboard at any time, and might overwrite your changes. For that reason, Databricks recommends that you make a copy and edit the copy rather than edit the original.

## Monitor listing usage metrics using system tables

If you have [system tables](<../25_Administration/system_tables/_index.md>) enabled in your account, you can use the Marketplace system tables to analyze consumer activity on your listings. For more information, see [Marketplace system tables reference](<../25_Administration/marketplace.md>).
