---
id: "TOOLS/Databricks/MS_Learn/18_Compute/single_user_fgac/01_Requirements_How_data_filtering_wo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-grained access control on dedicated compute - Requirements + How data filtering works on dedicated compute

[← overview](<_index.md>) · [View query performance when data filtering is engaged →](<02_View_query_performance_when_data_f.md>) · section 1/3 of [Fine-grained access control on dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how serverless compute provides data filtering with dedicated compute, enabling users to use dedicated compute to query tables that use row filters and column masks, dynamic views, materialized views, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use dedicated compute to query a view or table with fine-grained access controls:

- The dedicated compute resource must be on Databricks Runtime 15.4 LTS or above.
- The workspace must be [enabled for serverless compute](<../serverless.md#requirements>).

If your dedicated compute resource and workspace meet these requirements, then data filtering is run automatically.

Unlike standard compute, which enforces fine-grained access controls natively, dedicated compute uses the traditional Spark architecture, in which user code shares a JVM that has privileged access to the underlying machine. Applying row filters and column masks directly on dedicated compute would risk over-fetching, because a user could reach the unfiltered base data before the filters run.

To enforce fine-grained access controls without this risk, dedicated compute delegates filtering to your workspace's serverless compute, which is isolated by [Lakeguard](<../lakeguard.md>). Whenever a query accesses a database object with fine-grained access controls, the dedicated compute resource passes the query to your workspace's serverless compute to perform the data filtering. The filtered data is then transferred between the serverless and dedicated compute resources using temporary files on workspace-internal cloud storage.

Azure Databricks transfers the filtered data using [Cloud Fetch](<../../23_Developers/capability_6cf116.md#cloud-fetch-in-jdbc>), a capability that writes temporary result sets to internal workspace storage (your workspace's [DBFS root](<../../06_Data_guides/dbfs.md>)). Azure Databricks automatically garbage collects these files, marking them for deletion after 24 hours and permanently deleting them after an additional 24 hours.

This functionality applies to the following database objects:

- [Dynamic views](<../../06_Data_guides/dynamic.md>)
- Tables with [row filters or column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>)
- [Views](<../../06_Data_guides/views.md>) built over tables that the user does not have the `SELECT` privilege on
- [Materialized views](<../../09_Data_warehousing/materialized/_index.md>)
- [Streaming tables](<../../09_Data_warehousing/streaming/_index.md>)

In the following diagram, a user has the `SELECT` privilege on `table_1`, `view_2`, and `table_w_rls`, which has row filters applied. The user does not have the `SELECT` privilege on `table_2`, which is referenced by `view_2`.

![Diagram that shows how data filtering works](<../../_media/data_filtering_single_user_0094db_a8f056.png>)

The query on `table_1` is handled entirely by the dedicated compute resource, because no filtering is required. The queries on `view_2` and `table_w_rls` require data filtering to return the data that the user has access to. These queries are handled by the data filtering capability on serverless compute.

### Support for write operations

In Databricks Runtime 16.3 and above, you can write to tables that have row filters or column masks applied, using these options:

- The [MERGE INTO](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-merge-into) SQL command, which you can use to achieve `INSERT`, `UPDATE`, and `DELETE` functionality.
- The [Delta merge operation](<../../07_Data_Engineering/merge/_index.md>).
- The `DataFrame.write.mode("append")` API.

To achieve `INSERT`, `UPDATE`, and `DELETE` functionality, you can use a staging table and the `MERGE INTO` statement’s `WHEN MATCHED` and `WHEN NOT MATCHED` clauses.

The following is an example of an `UPDATE` using `MERGE INTO`:

```sql
MERGE INTO target_table AS t
USING source_table AS s
ON t.id = s.id
WHEN MATCHED THEN
  UPDATE SET
    t.column1 = s.column1,
    t.column2 = s.column2;
```

The following is an example of an INSERT using MERGE INTO:

```sql
MERGE INTO target_table AS t
USING source_table AS s
ON t.id = s.id
WHEN NOT MATCHED THEN
INSERT (id, column1, column2) VALUES (s.id, s.column1, s.column2);
```

The following is an example of a DELETE using MERGE INTO:

```sql
MERGE INTO target_table AS t
USING source_table AS s ON t.id = s.id
WHEN MATCHED AND s.some_column = TRUE THEN DELETE;
```

### Support for DDL, SHOW, DESCRIBE, and other commands

In Databricks Runtime 17.1 and above, you can use the following commands in combination with fine-grained access-controlled objects on dedicated compute:

- [DDL statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#ddl-statements)
- [SHOW statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#show-statements)
- [DESCRIBE statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#describe-statements)
- [OPTIMIZE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-optimize)
- [DESCRIBE HISTORY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-describe-history)
- [FSCK REPAIR TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-fsck) (Databricks Runtime 17.2 and above)

If required, these commands automatically run on serverless compute.

Some commands are not supported, including [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum), [RESTORE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-restore), and [REORG TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-reorg-table).

## Serverless compute costs

Customers are charged for the serverless compute resources that perform data filtering operations. For pricing information, see [Platform Tiers and Add-Ons](https://www.databricks.com/product/pricing/platform-addons).

Users with access can query the `system.billing.usage` table to see how much they've been charged. For example, the following query breaks down compute costs by user:

```sql
SELECT usage_date,
sku_name,
 identity_metadata.run_as,
SUM(usage_quantity) AS `DBUs consumed by FGAC`
FROM system.billing.usage
WHERE usage_date BETWEEN '2024-08-01' AND '2024-09-01'
 AND billing_origin_product = 'FINE_GRAINED_ACCESS_CONTROL'
GROUP BY 1, 2, 3 ORDER BY 1;
```
