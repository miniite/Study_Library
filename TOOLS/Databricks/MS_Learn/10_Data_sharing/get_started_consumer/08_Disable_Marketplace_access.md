---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/get_started_consumer/08_Disable_Marketplace_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces) - Disable Marketplace access

[← Participate in private exchanges](<07_Participate_in_private_exchanges.md>) · [overview ↑](<_index.md>) · section 8/8 of [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to access data products in Databricks Marketplace. This article is intended for data consumers on Databricks workspaces that are enabled for Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, all users in any Unity Catalog-enabled workspace have the ability to request data products in Databricks Marketplace. In other words, the `account users` group has the `USE MARKETPLACE ASSETS` privilege on all Unity Catalog metastores unless a metastore admin revokes that privilege.

This privilege does not grant the ability to participate in financial transactions with data providers. All financial transactions take place outside Azure Databricks. This privilege does grant the ability to access data products that are labelled **Free and instantly available** and data products that have already been purchased. Accessing such data products creates new read-only catalogs in Azure Databricks that are owned by the requestor, who can grant read-only access to other users.

A metastore admin can disable all users' ability to request data products in Databricks Marketplace by revoking the `USE MARKETPLACE ASSETS` privilege from the `account users` group on the Unity Catalog metastore. If you do revoke this privilege, users can continue to browse the Databricks Marketplace in their workspace but cannot request data products.

**Permission required**: Metastore admin

Note

If your workspace was enabled for Unity Catalog automatically, you might not have a metastore admin. For more information, see [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

### Catalog Explorer

To revoke the `USE MARKETPLACE ASSETS` privilege for the `account users` group:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the link icon next to the metastore name at the top left.
3. Find the row that grants `account users` the `USE MARKETPLACE ASSETS` privilege.
4. Click the checkbox next to the row and click the **Revoke** button.
5. Confirm the revoke action.
6. Grant the privilege to any specific users and groups you like by clicking the **Grant button**.

### SQL

To revoke the `USE MARKETPLACE ASSETS` privilege for the `account users` group, run the following command in a notebook or the Databricks SQL query editor.

```sql
REVOKE USE MARKETPLACE ASSETS ON METASTORE FROM `account users`;
```

To grant the `USE MARKETPLACE ASSETS` privilege to a specific user or group, run the following command in a notebook or the Databricks SQL query editor.

```sql
GRANT USE MARKETPLACE ASSETS ON METASTORE TO `<user-or-group>`;
```

If you don't want your users to be able to view the Marketplace home page at all, contact your Azure Databricks account team.

## Known issues

If a request for access is rejected by the data provider, you cannot request the same data product again. If you encounter this issue, contact your provider or Azure Databricks account team.

## Share your feedback

We'd love to hear what you think about Databricks Marketplace.

- Have feedback? Go to **Learn > Provide feedback** on the Marketplace home page.
- Want to see additional datasets in the marketplace? Click **Suggest a product** on the Marketplace home page banner.

## Next steps

- [Manage Marketplace requests and data that has been shared with you](<../manage_requests_consumer.md>)
