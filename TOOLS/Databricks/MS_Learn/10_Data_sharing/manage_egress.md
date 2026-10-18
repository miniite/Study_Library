---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_egress"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-egress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and manage OpenSharing egress costs (for providers)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-egress)

<!-- explainer:start -->
> **From Microsoft Learn** - Reduce OpenSharing egress costs as a data provider when sharing data across regions or clouds, using DEEP CLONE replication, change data feed (CDF), and Cloudflare R2 storage to avoid cross-region fees.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-egress](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-egress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes tools that you can use to monitor and manage cloud vendor egress costs when you share data and AI assets using OpenSharing.

Unlike other data sharing platforms, OpenSharing does not require data replication. This model has many advantages, but your cloud vendor might charge data egress fees when you share data across clouds or regions. If you use OpenSharing to share data and AI assets within a region, you incur no egress cost.

If you use [SecureConnect](<secureconnect_provider/04_Billing.md#billing>), Azure Databricks bills the data transfer rather than your cloud vendor.

To monitor and manage egress charges, Databricks provides:

- [Instructions for replicating data between regions to avoid egress fees](#replicate).
- [Support for Cloudflare R2 storage to avoid egress fees](#r2).

## Replicate data to avoid egress costs

One approach to avoiding egress costs is for the provider to create and sync local replicas of shared data in regions that their recipients are using. Another approach is for recipients to clone the shared data to local regions for active querying, setting up syncs between the shared table and the local clone. This section discusses a number of replication patterns.

### Use Delta deep clone for incremental replication

Providers can use `DEEP CLONE` to replicate Delta tables to external locations across the regions that they share to. Deep clones copy the source table data and metadata to the clone target. Deep clones also enable incremental updates by identifying new data in the source table and refreshing the target accordingly.

```sql
CREATE TABLE [IF NOT EXISTS] table_name DEEP CLONE source_table_name
   [TBLPROPERTIES clause] [LOCATION path];
```

You can schedule a Databricks job to refresh target table data incrementally with recent updates in the shared table, using the following command:

```sql
CREATE OR REPLACE TABLE table_name DEEP CLONE source_table_name;
```

See [Clone a table on Azure Databricks](<../21_Tables/clone_2e9b9b/_index.md>) and [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>).

### Enable change data feed (CDF) on shared tables for incremental replication

When a table is shared with its CDF, the recipient can access the changes and merge them into a local copy of the table, where users perform queries. In this scenario, recipient access to the data does not cross region boundaries, and egress is limited to refreshing a local copy. If the recipient is on Databricks, they can use a Databricks workflow job to propagate changes to a local replica.

To share a table with CDF, you must enable CDF on the table and share it `WITH HISTORY`.

For more information about using CDF, see [Use change data feed on Azure Databricks](<../21_Tables/change_data_feed/_index.md>) and [Add tables to a share](<create_share/_index.md>).

## Use Cloudflare R2 replicas or migrate storage to R2

Cloudflare R2 object storage incurs no egress fees. Replicating or migrating data that you share to R2 enables you to share data using OpenSharing without incurring egress fees. However, this does not apply to view sharing, which might still incur egress costs. This section describes how to replicate data to an R2 location and enable incremental updates from source tables.

### Requirements

- Databricks workspace enabled for Unity Catalog.
- Databricks Runtime 14.3 or above, or SQL warehouse 2024.15 or above.
- Cloudflare account. See <https://dash.cloudflare.com/sign-up>.
- Cloudflare R2 Admin role. See the [Cloudflare roles documentation](https://developers.cloudflare.com/fundamentals/setup/manage-members/roles/#account-scoped-roles).
- `CREATE STORAGE CREDENTIAL` privilege on the Unity Catalog metastore attached to the workspace. Account admins and metastore admins have this privilege by default.
- `CREATE EXTERNAL LOCATION` privilege on both the metastore and the storage credential referenced in the external location. Metastore admins have this privilege by default.
- `CREATE MANAGED STORAGE` privilege on the external location.
- `CREATE CATALOG` on the metastore. Metastore admins have this privilege by default.

### Limitations for Cloudflare R2

Providers can't share R2 tables that use liquid clustering and V2 checkpoint.

### Mount an R2 bucket as an external location in Azure Databricks

1. Create a Cloudflare R2 bucket.

   See [Step 1: Configure an R2 bucket](<../06_Data_guides/external_locations_r2/_index.md>).
2. Create a storage credential in Unity Catalog that gives access to the R2 bucket.

   See [Step 2: Create the storage credential](<../06_Data_guides/external_locations_r2/_index.md>).
3. Use the storage credential to create an external location in Unity Catalog.

   See [Step 3: Create the external location](<../06_Data_guides/external_locations_r2/_index.md>).

### Create a new catalog using the external location

Create a catalog that uses the new external location as its managed storage location.

See [Create catalogs](<../06_Data_guides/create_catalog/_index.md>).

When you create the catalog, do the following:

#### Catalog Explorer

- Select a **Standard** catalog type.
- Under **Storage location**, select **Select a storage location** and enter the path to the R2 bucket you defined as an external location. For example, `r2://mybucket@my-account-id.r2.cloudflarestorage.com`

#### SQL

Use the path to the R2 bucket you defined as an external location. For example:

```sql
  CREATE CATALOG IF NOT EXISTS my-r2-catalog
    MANAGED LOCATION 'r2://mybucket@my-account-id.r2.cloudflarestorage.com'
    COMMENT 'Location for managed tables and volumes to share using Delta Sharing';
```

### Clone the data you want to share to a table in the new catalog

Use `DEEP CLONE` to replicate tables in Azure Data Lake Storage to the new catalog that uses R2 for managed storage. Deep clones copy the source table data and metadata to the clone target. Deep clones also enable incremental updates by identifying new data in the source table and refreshing the target accordingly.

```sql
CREATE TABLE IF NOT EXISTS new_catalog.schema1.new_table DEEP CLONE old_catalog.schema1.source_table
  LOCATION 'r2://mybucket@my-account-id.r2.cloudflarestorage.com';
```

You can schedule a Databricks job to refresh target table data incrementally with recent updates in the source table, using the following command:

```sql
CREATE OR REPLACE TABLE new_catalog.schema1.new_table DEEP CLONE old_catalog.schema1.source_table;
```

See [Clone a table on Azure Databricks](<../21_Tables/clone_2e9b9b/_index.md>) and [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>).

### Share the new table

When you create the share, add the tables that are in the new catalog, stored in R2. The process is the same as adding any table to a share.

See [Create shares for OpenSharing](<create_share/_index.md>).
