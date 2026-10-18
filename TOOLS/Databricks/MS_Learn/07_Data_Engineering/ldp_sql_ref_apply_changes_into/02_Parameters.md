---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_apply_changes_into/02_Parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AUTO CDC INTO (pipelines) - Parameters

[← Syntax](<01_Syntax.md>) · [Notes →](<03_Notes.md>) · section 2/3 of [AUTO CDC INTO (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Read changes from a CDC source and apply them to a streaming table in Lakeflow pipelines SQL with the `AUTO CDC ... INTO` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **`ONCE`**

  Specifying `ONCE` means that this performs a one-time insert, or backfill, into the target table. It is not re-run if the pipeline it is in gets refreshed, except in the case of a full refresh.

  This clause is optional.
- **`flow_name`**

  The name of the flow to create.
- **`source`**

  The source for the data. The source must be a **streaming** source. Use the STREAM keyword to use streaming semantics to read from the source. If the read encounters a change or deletion to an existing record, an error is thrown. It is safest to read from static or append-only sources. To ingest data that has change commits, you can use Python and the `skipChangeCommits` option to handle errors.

  For more information on streaming data, see [Transform data with pipelines](<../transform/_index.md>).
- **`KEYS`**

  The column or combination of columns that uniquely identify a row in the source data. The values in these columns are used to identify which CDC events apply to specific records in the target table.

  To define a combination of columns, use a comma-separated list of columns.

  This clause is required.
- **`IGNORE NULL UPDATES`**

  Allows ingesting updates containing a subset of the target columns. When a CDC event matches an existing row and `IGNORE NULL UPDATES` is specified, columns with a `null` value retain their existing values in the target. This also applies to nested columns with a `null` value.

  For partial updates, add an `ON` clause to control which columns ignore `null` values:

  - `IGNORE NULL UPDATES ON columnList`: only the listed columns retain their existing values when the incoming value is `null`. All other columns apply explicit `null` values.
  - `IGNORE NULL UPDATES ON * EXCEPT (exceptColumnList)`: all columns except those listed retain their existing values when the incoming value is `null`. The listed columns apply explicit `null` values.

  This clause is optional.

  The default is to overwrite existing columns with `null` values.
- **`APPLY AS DELETE WHEN`**

  Specifies when a CDC event should be treated as a `DELETE` rather than an upsert.

  For SCD type 2 sources, to handle out-of-order data, the deleted row is temporarily retained as a tombstone in the underlying Delta table, and a view is created in the metastore that filters out these tombstones. The retention interval can be configured with the `pipelines.cdc.tombstoneGCThresholdInSeconds` [table property](<../properties/_index.md>).

  This clause is optional.
- **`APPLY AS TRUNCATE WHEN`**

  Specifies when a CDC event should be treated as a full table `TRUNCATE`. Because this clause triggers a full truncate of the target table, it should be used only for specific use cases requiring this functionality.

  The `APPLY AS TRUNCATE WHEN` clause is supported only for SCD type 1. SCD type 2 does not support the truncate operation.

  This clause is optional.
- **`SEQUENCE BY`**

  The column name specifying the logical order of CDC events in the source data. The pipeline processing uses this sequencing to handle change events that arrive out of order.

  If multiple columns are needed for sequencing, use a `STRUCT` expression: it orders by the first struct field first, then by the second field if there's a tie, and so on.

  Specified columns must be sortable data types.

  This clause is required.
- **`SYSTEM SEQUENCE BY`**

  Important

  Bitemporal AUTO CDC is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

  The column name specifying the system time at which each CDC event is known to the system. Used with `STORED AS BITEMPORAL` to track changes across both business time (`SEQUENCE BY`) and system time. See [Bitemporal AUTO CDC](<../cdc_advanced/_index.md>).

  Specified columns must be sortable data types.

  This clause is optional and applies only to bitemporal tables.
- **`COLUMNS`**

  Specifies a subset of columns to include in the target table. You can either:

  - Specify the complete list of columns to include: `COLUMNS (userId, name, city)`.
  - Specify a list of columns to exclude: `COLUMNS * EXCEPT (operation, sequenceNum)`

  This clause is optional.

  The default is to include all columns in the target table when the `COLUMNS` clause is not specified.
- **`STORED AS`**

  Whether to store records as SCD type 1, SCD type 2, or bitemporal.

  Set to `BITEMPORAL` to track changes across both business time and system time. Bitemporal requires `SYSTEM SEQUENCE BY` and is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Bitemporal AUTO CDC](<../cdc_advanced/_index.md>).

  This clause is optional.

  The default is SCD type 1.
- **`TRACK HISTORY ON`**

  Specifies a subset of output columns to generate history records when there are any changes to those specified columns. You can either:

  - Specify the complete list of columns to track: `COLUMNS (userId, name, city)`.
  - Specify a list of columns to be excluded from tracking: `COLUMNS * EXCEPT (operation, sequenceNum)`

  This clause is optional. The default is to track history for all the output columns when there are any changes, equivalent to `TRACK HISTORY ON *`.
- **`COLUMNS TO UPDATE`**

  Specifies the name of a source column that holds, for each change record, the set of columns to update as an array of column-name strings (`array<string>`). Columns not in the array keep their existing target values, while listed columns are written from the source, including explicit `null` values.

  Use this clause for partial updates when each change record updates a different set of columns and you need to apply explicit `null` values.

  You cannot use `COLUMNS TO UPDATE` together with `IGNORE NULL UPDATES`, and it is not supported for bitemporal tables.

  This clause is optional.
