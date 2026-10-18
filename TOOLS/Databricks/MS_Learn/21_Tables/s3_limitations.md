---
id: "TOOLS/Databricks/MS_Learn/21_Tables/s3_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/s3-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake limitations on S3

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/delta/s3-limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for Delta Lake limitations on AWS S3, including bucket versioning restrictions, multi-cluster write constraints, and risks when deleting files from S3.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/s3-limitations](https://learn.microsoft.com/en-us/azure/databricks/delta/s3-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake on Azure Databricks has specific limitations when storing tables in Amazon S3, including bucket versioning constraints, multi-cluster write restrictions, and risks from deleting files directly.

## Bucket versioning and Delta Lake

Databricks recommends that you don't turn on bucket versioning for buckets that store Delta Lake data, including Unity Catalog managed tables. Delta Lake implements its own versioning and garbage collection.

When you turn on bucket versioning, S3 retains copies of metadata and data files that manual and automated processes on Azure Databricks consider deleted. This includes data files that `VACUUM` would permanently delete and transaction logs cleaned up automatically during regular Delta Lake table operations.

Important

If you choose to use bucket versioning, Databricks recommends retaining three versions and implementing a lifecycle management policy that retains versions for 7 days or less for all S3 buckets with versioning enabled.

If you encounter performance slowdown on tables stored in buckets with versioning enabled, mention that bucket versioning is enabled when contacting Databricks support.

## Multi-cluster write limitations

Warning

To avoid potential data corruption and data loss issues, Databricks recommends that you don't modify the same Delta Lake table stored in S3 from different workspaces.

The *eventually consistent* model used in Amazon S3 can lead to potential problems when multiple systems or clusters modify data in the same table simultaneously.

Azure Databricks and Delta Lake support multi-cluster writes by default, meaning that queries writing to a table from multiple clusters at the same time won't corrupt the table. For Delta Lake tables stored on S3, this guarantee is limited to a single Azure Databricks workspace.

The following features are not supported when running in this mode:

- [Server-Side Encryption with Customer-Provided Encryption Keys](https://docs.aws.amazon.com/AmazonS3/latest/dev/ServerSideEncryptionCustomerKeys.html)
- S3 paths with credentials in a cluster that cannot access [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html)

You can turn off multi-cluster writes by setting `spark.databricks.delta.multiClusterWrites.enabled` to `false`. If they are turned off, writes to a single table *must* originate from a single cluster.

Warning

Turning off `spark.databricks.delta.multiClusterWrites.enabled` and modifying the same Delta Lake table from *multiple* clusters concurrently might cause data loss or data corruption.

## Stale data after deleting files with `rm -rf`

Don't use `rm -rf` to drop a Delta Lake table. See [Drop or replace a table](<drop_table.md>).
