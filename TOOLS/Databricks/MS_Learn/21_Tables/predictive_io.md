---
id: "TOOLS/Databricks/MS_Learn/21_Tables/predictive_io"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-io"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is predictive I/O?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-io)

<!-- explainer:start -->
> **From Microsoft Learn** - Predictive I/O on Photon-enabled Azure Databricks compute accelerates selective scans and reduces data rewritten during updates, deletes, and merges.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-io](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-io); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Predictive I/O is a collection of Azure Databricks optimizations that speed up reading and updating data:

- **Accelerated reads** speed up selective queries that would otherwise scan far more data than they return.
- **Accelerated updates** reduce the data rewritten when an update, delete, or merge changes only a few rows in a file.

Predictive I/O is exclusive to the Photon engine on Azure Databricks. See [What is Photon?](<../18_Compute/photon.md>).

## When predictive I/O applies

Predictive I/O runs automatically. You don't turn it on for individual queries. To benefit:

- Run queries on serverless or pro SQL warehouses, or on Photon-enabled clusters. See [Use predictive I/O to accelerate reads](#reads).
- Enable deletion vectors on tables with frequent `DELETE`, `MERGE`, or `UPDATE` operations to get accelerated updates. See [Use predictive I/O to accelerate updates](#updates).

Predictive I/O also supersedes Bloom filter indexes. See [Bloom filter indexes (deprecated)](<bloom_filters.md>).

## Use predictive I/O to accelerate reads

Predictive I/O is used to accelerate data scanning and filtering performance for all operations on supported compute types.

Important

Predictive I/O reads are supported by the serverless and pro types of SQL warehouses, and Photon-accelerated clusters running Databricks Runtime 11.3 LTS and above.

Predictive I/O improves scanning performance by applying deep learning techniques to:

- Determine the most efficient access pattern to read the data and scan only the data that is actually needed.
- Eliminate the decoding of columns and rows that are not required to generate query results.
- Calculate the probabilities of the search criteria in selective queries matching a row. As queries run, Predictive I/O uses these probabilities to anticipate where the next matching row occurs and read only that data from cloud storage.

## Use predictive I/O to accelerate updates

Predictive I/O for updates are used automatically for all tables that have deletion vectors enabled on these Photon-enabled compute types:

- Serverless SQL warehouses.
- Pro SQL warehouses.
- Clusters running Databricks Runtime 14.0 and above.

Note

Support for predictive I/O for updates is present in Databricks Runtime 12.2 LTS and above, but Databricks recommends using 14.0 and above for best performance.

See [Deletion vectors in Databricks](<deletion_vectors.md>).

Important

A workspace admin setting controls whether deletion vectors are auto-enabled for new Delta Lake tables. See [Auto-enable deletion vectors](<../25_Administration/deletion_vectors.md>).

You enable support for deletion vectors on a Delta Lake table by setting a Delta Lake table property. You enable deletion vectors during table creation or alter an existing table, for example:

```sql
CREATE TABLE <table-name> [options] TBLPROPERTIES ('delta.enableDeletionVectors' = true);

ALTER TABLE <table-name> SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);
```

Warning

When you enable deletion vectors, the table protocol version is upgraded. After upgrading, the table is not readable by Delta Lake clients that do not support deletion vectors. See [Delta Lake feature compatibility and protocols](<feature_compatibility/_index.md>).

For a list of clients that support deletion vectors, see [Client compatibility](<deletion_vectors.md#compatibility>).

In Databricks Runtime 14.1 and above, you can drop the deletion vectors table feature to enable compatibility with other Delta clients. See [Drop a Delta Lake table feature and downgrade table protocol](<drop_feature.md>).

Predictive I/O leverages deletion vectors to accelerate updates by reducing the frequency of full file rewrites during data modification on Delta Lake tables. Predictive I/O optimizes `DELETE`, `MERGE`, and `UPDATE` operations.

Rather than rewriting all records in a data file when any record is updated or deleted, predictive I/O uses deletion vectors to indicate records have been removed from the target data files. Supplemental data files are used to indicate updates.

Subsequent reads on the table resolve current table state by applying the noted changes to the most recent table version.

Important

Predictive I/O updates share all limitations with deletion vectors. In Databricks Runtime 12.2 LTS and greater, these limitations apply:

- OpenSharing is not supported on tables with deletion vectors enabled.
- You cannot generate a manifest file for a table with deletion vectors present. Run `REORG TABLE ... APPLY (PURGE)` and ensure no concurrent write operations are running in order to generate a manifest.
- You cannot incrementally generate manifest files for a table with deletion vectors enabled.
