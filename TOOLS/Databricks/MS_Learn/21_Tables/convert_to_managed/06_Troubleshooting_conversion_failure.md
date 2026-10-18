---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/06_Troubleshooting_conversion_failure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Troubleshooting conversion failures

[← Path-based redirect](<05_Path_based_redirect.md>) · [Roll back a managed table conversion →](<07_Roll_back_a_managed_table_conversi.md>) · section 6/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to resolve common issues when converting external tables to Unity Catalog managed tables using `SET MANAGED`.

### `VERSIONED_CLONE_INTERNAL_ERROR.EXISTING_FILE_VALIDATION_FAILED`

If the conversion fails, always retry using the same Databricks Runtime version. Metadata can be serialized differently across versions, which causes a `VERSIONED_CLONE_INTERNAL_ERROR.EXISTING_FILE_VALIDATION_FAILED` failure if you retry a conversion on a different Databricks Runtime version.

### Cluster shutdown during conversion

If your cluster shuts down during conversion, the command might fail with `DELTA_ALTER_TABLE_SET_MANAGED_INTERNAL_ERROR`. Retry the command to resume the conversion.

### Corrupted external table

If the external table is already corrupted (for example, not valid table state), the conversion might fail with errors such as `DELTA_TRUNCATED_TRANSACTION_LOG`, `DELTA_TXN_LOG_FAILED_INTEGRITY`, or `DELTA_STATE_RECOVER_ERRORS`. Before attempting conversion, verify that you can run basic operations on the external table, such as `DESCRIBE DETAIL`.

### File validation failure

The `SET MANAGED` command validates that it copied all files in the latest snapshot of the table to the new managed table location. If any files are missing, the command fails with a [`DELTA_ALTER_TABLE_SET_MANAGED_FAILED.FILE_VALIDATION_FAILED`](https://learn.microsoft.com/en-us/azure/databricks/error-messages/delta-alter-table-set-managed-failed-error-class#file_validation_failed) error.

To resolve this issue:

1. Check your Spark driver logs to identify which files could not be migrated.
2. Verify that these files exist at the source external table location and are accessible.
3. Retry the `ALTER TABLE ... SET MANAGED` command.

If the issue persists, contact Databricks support.
