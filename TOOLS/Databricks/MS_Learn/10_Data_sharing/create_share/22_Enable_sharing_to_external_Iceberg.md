---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/22_Enable_sharing_to_external_Iceberg"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Enable sharing to external Iceberg clients

[← Add notebook files to a share](<21_Add_notebook_files_to_a_share.md>) · [overview ↑](<_index.md>) · section 22/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share Delta tables, managed Iceberg tables, foreign Iceberg tables, views, materialized views, and streaming tables with external Iceberg clients that use the Apache Iceberg REST Catalog API.

Before sharing, verify that you meet the [OpenSharing requirements](#requirements) needed to add your data asset to a share.

Note

This feature is different from [sharing managed Iceberg tables](#managed-iceberg).

### Additional limitations

- Assets using default storage cannot be shared to external Iceberg clients. See [Default storage in Databricks](<../../25_Administration/default_storage.md>).

### Share with external Iceberg clients

To share data assets with external Iceberg clients:

1. If you are sharing a Delta table, configure each Delta table with `IcebergCompatV3` to expose it as an Iceberg-compatible table. This enables asynchronous generation of Iceberg metadata alongside standard Delta operations. Check that you meet the requirements and observe the limitations for Iceberg v3. To learn how to enable Iceberg v3 on a table, see [Use Apache Iceberg v3 features](<../../21_Tables/iceberg_v3.md>).

   If you are sharing to Snowflake, only uniform-enabled tables appear for the recipient. Other tables are filtered.

   Note

   Use `DESCRIBE HISTORY` to confirm that Iceberg metadata generation completed before the table can be queried from Iceberg clients.
2. Add the data asset to a share. For detailed instructions, see:

   - [Add tables to a share](#add-tables)
   - [Add views to a share](#views)
   - [Add materialized views to a share](#materialized-views)
   - [Add streaming tables to a share](#streaming-tables)
   - [Add foreign Iceberg tables to a share](#foreign-iceberg)

   Important

   Provider-side data materialization is triggered if you share views, materialized views, or streaming tables, which might lead to the accumulation of compute costs. For more information, see [How do I incur and check OpenSharing costs?](<../opensharing/_index.md>).
3. Share with your open recipient. For instructions on how to create a recipient and grant them access to the share, see [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<../create_recipient_token/_index.md>) or [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>).

## Additional resources

- [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>)
- [Manage shares for OpenSharing](<../manage_share/_index.md>)
- [Manage data recipients for OpenSharing](<../manage_recipients/_index.md>)
