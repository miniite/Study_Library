---
id: "TOOLS/Databricks/MS_Learn/18_Compute/single_user_fgac/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-grained access control on dedicated compute - Limitations

[← View query performance when data filtering is engaged](<02_View_query_performance_when_data_f.md>) · [overview ↑](<_index.md>) · section 3/3 of [Fine-grained access control on dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how serverless compute provides data filtering with dedicated compute, enabling users to use dedicated compute to query tables that use row filters and column masks, dynamic views, materialized views, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Fine-grained access control doesn't depend on or respect [serverless compute access controls](<../manage_serverless_compute.md>). A user's access to the dedicated compute determines whether they can use fine-grained access control; the serverless compute that performs data filtering runs regardless of the user's permissions on the default serverless compute objects.
- Only batch reads are supported on streaming tables. Tables with row filters or column masks don't support streaming workloads on dedicated compute.
- The default catalog (`spark.sql.catalog.spark_catalog`) cannot be modified.
- `spark.catalog.listColumns()` is not supported. Instead, you can use `SHOW COLUMNS IN` to list column names, `SHOW PARTITIONS` to list partition columns, or `DESCRIBE TABLE [EXTENDED [AS JSON]]` to get a detailed table description.
- In Databricks Runtime 17.0 and below, `spark.catalog.tableExists()` is not supported for tables with fine-grained access controls.
- In Databricks Runtime 16.2 and below, there is no support for write or refresh table operations on tables that have row filters or column masks applied.

  Specifically, DML operations, such as `INSERT`, `DELETE`, `UPDATE`, `REFRESH TABLE`, and `MERGE`, are not supported. You can only read (`SELECT`) from these tables.
- In Databricks Runtime 16.3 and above, write table operations such as `INSERT`, `DELETE`, and `UPDATE` are not supported, but can be done using `MERGE`, which is supported.
- When using `DeltaTable.forName()` or `DeltaTable.forPath()` on dedicated compute with FGAC-enabled tables, only the `merge()` and `toDF()` operations are supported. For other DeltaTable operations, use the corresponding SQL commands instead. For example, instead of `history()`, use `DESCRIBE HISTORY` and instead of `clone()`, use `SHALLOW CLONE` or `DEEP CLONE`.
- In Databricks Runtime 16.2 and below, self-joins are blocked by default when data filtering is called because these queries might return different snapshots of the same remote table. However, you can enable these queries by setting `spark.databricks.remoteFiltering.blockSelfJoins` to `false` on compute you are running these commands on.

  In Databricks Runtime 16.3 and above, snapshots are automatically synchronized between dedicated and serverless compute resources. Because of this synchronization, self-join queries that use the data filtering functionality return identical snapshots and are enabled by default. The exceptions are materialized views and any views, materialized views, and streaming tables shared using OpenSharing. For these objects, self-joins are blocked by default, but you can enable these queries by setting `spark.databricks.remoteFiltering.blockSelfJoins` to false on compute you are running these commands on.

  If you enable self-join queries for materialized views and any views, materialized views, and streaming tables, you must ensure that there are no concurrent writes to the objects being joined.

- No support in Docker images.
- No support when using Databricks Container Services.

- You must open ports 8443 and 8444 to enable fine-grained access control on dedicated compute. See [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../../26_Security_compliance/vnet_inject/_index.md>).
