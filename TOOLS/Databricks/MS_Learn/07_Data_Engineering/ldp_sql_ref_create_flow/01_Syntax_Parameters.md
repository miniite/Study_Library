---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_flow/01_Syntax_Parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FLOW (pipelines) - Syntax + Parameters

[← overview](<_index.md>) · [Examples →](<02_Examples.md>) · section 1/2 of [CREATE FLOW (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Create a flow or backfill for a streaming table in Lakeflow pipelines SQL with the `CREATE FLOW` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```
CREATE FLOW flow_name [COMMENT comment] AS
{
  AUTO CDC [ONCE] INTO target_table create_auto_cdc_flow_spec |
  AUTO CDC [ONCE] INTO target_table create_auto_cdc_from_snapshot_spec |
  INSERT [ONCE] INTO target_table BY NAME [ replace_using_spec | REPLACE WHERE condition ] query
}

create_auto_cdc_from_snapshot_spec
  FROM SNAPSHOT ( snapshot_query )
  [ WITH VERSION ( version_query ) ]
  KEYS ( key [, ...] )
  [ STORED AS { SCD TYPE 1 | SCD TYPE 2 } ]
  [ TRACK HISTORY ON { col_list | * EXCEPT ( col_list ) } ]

replace_using_spec
  REPLACE USING ( column_name [, ...] ) SEQUENCE BY sequence_column
```

- **flow\_name**

  The name of the flow to create.
- **COMMENT**

  An optional description for the flow.
- **[AUTO CDC INTO](<../ldp_sql_ref_apply_changes_into/_index.md>)**

  An `AUTO CDC ... INTO` statement that defines the flow, with a `create_auto_cdc_flow_spec`. You must either include an `AUTO CDC ... INTO` statement, or an `INSERT INTO` statement. Use `AUTO CDC ... INTO` when the source query uses change data semantics.

  For more information, see [AUTO CDC INTO (pipelines)](<../ldp_sql_ref_apply_changes_into/_index.md>).
- **AUTO CDC ... FROM SNAPSHOT**

  An `AUTO CDC ... INTO` statement that derives changes by comparing snapshots instead of reading a change feed. Use this form when change data capture is not enabled on the source and only full snapshots are available. The source is specified in two parts: a required `FROM SNAPSHOT (snapshot_query)` clause that reads the snapshot data, and an optional `WITH VERSION (version_query)` clause that selects the next snapshot version to process. See [How AUTO CDC FROM SNAPSHOT works](<../cdc/_index.md>).

  - **FROM SNAPSHOT (snapshot\_query)**

    Required. A query that reads the snapshot data for the version selected by `WITH VERSION (...)`. The engine diffs the result against the previously committed snapshot to derive inserts, updates, and deletes, and merges them into the target using `KEYS` for row identity and `STORED AS` to determine how changes are stored.

    Call [current\_snapshot\_version()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_snapshot_version) inside this query to reference the version selected by `WITH VERSION (...)`. If `WITH VERSION (...)` is not specified, `current_snapshot_version()` is not callable inside `FROM SNAPSHOT (...)`.

    When `WITH VERSION (...)` is omitted, the engine reads the source directly through `FROM SNAPSHOT (...)`, and the snapshot query runs only during the initial load, while the target has no committed data and no committed snapshot state. On any later update, when the target already contains data or has committed snapshot state, the flow fails with `AUTO_CDC_FROM_SNAPSHOT_NON_EMPTY_TARGET_WITHOUT_VERSION`. To process snapshots across multiple updates, use `WITH VERSION (...)`.
  - **WITH VERSION (version\_query)**

    Optional. A query that selects the next snapshot version to process. It must return exactly one column of an orderable type and either 0 or 1 rows. When it returns 1 row, the value must be non-null. The column can be a scalar value, such as a `BIGINT`, or a `STRUCT` whose fields are all orderable. A version query that returns more than one column, more than one row, or a null value fails the flow with `INVALID_AUTO_CDC_FROM_SNAPSHOT_VERSION_QUERY`.

    During one pipeline update, the engine repeats the following steps: it evaluates the version query; if the query returns 0 rows, it stops processing this flow for the current update; if the query returns 1 row, the engine exposes that value through [current\_snapshot\_version()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_snapshot_version), evaluates the snapshot query, commits the resulting snapshot, and exposes the committed version through [last\_snapshot\_version()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_snapshot_version). The engine then re-evaluates the version query to select the next version. A single pipeline update processes versions in order until the version query returns no rows.

    Every version returned after a successful commit must be greater than the previously committed version; a non-increasing version fails the update with `APPLY_CHANGES_FROM_SNAPSHOT_ERROR.OUT_OF_ORDER_SNAPSHOT_VERSION`. The version value's data type must remain unchanged across snapshot commits; a data type change fails the update with `AUTO_CDC_FROM_SNAPSHOT_VERSION_SCHEMA_CHANGED`. A full refresh clears the persisted version state.
  - **KEYS**

    Required. The primary key columns used to identify rows across snapshots for change detection.
  - **`STORED AS { SCD TYPE 1 | SCD TYPE 2 }`**

    Optional. Specifies how changes are stored in the target table. The default is `SCD TYPE 1`.
  - **`TRACK HISTORY ON { col_list | * EXCEPT (col_list) }`**

    Optional. Applies only with `SCD TYPE 2`. Specifies which columns trigger a new history row when they change. Provide either an explicit column list or `* EXCEPT (col_list)` to track every column except the ones listed.

  Snapshot CDC does not support `WHERE` or `SEQUENCE BY`. Cross-snapshot ordering is expressed through `WITH VERSION (...)`.
- **target\_table**

  The table to update. This must be a Streaming table.
- **INSERT INTO**

  Defines a table query that is inserted into to the target table. If the `ONCE` option is not supplied, the query must be a **streaming** query. Use the STREAM keyword to use streaming semantics to read from the source. If the read encounters a change or deletion to an existing record, an error is thrown. It is safest to read from static or append-only sources. To ingest data that has change commits, you can use Python and the `skipChangeCommits` option to handle errors.

  `INSERT INTO` is mutually exclusive with `AUTO CDC ... INTO`. Use `AUTO CDC ... INTO` when the source data includes change data capture (CDC) functionality. Use `INSERT INTO` when the source does not.

  For more information on streaming data, see [Transform data with pipelines](<../transform/_index.md>).
- **REPLACE USING ( [column\_name](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers) [, ...] ) SEQUENCE BY sequence\_column**

  Important

  This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Requires Databricks Runtime 18.2 and above.

  Defines the flow as a `REPLACE USING` flow, which replaces all rows in the target table matching the specified key columns and leaves all other rows untouched. Use `REPLACE USING` when your source is a series of partial snapshots keyed by column. `SEQUENCE BY` orders the updates so the highest sequence for a key wins, even when updates arrive out of order.

  Specify at least one key column and exactly one `SEQUENCE BY` column. The query must be a streaming query, and `BY NAME` is required. `REPLACE USING` can't be combined with `ONCE` or with `AUTO CDC ... INTO`.

  For more information, see [Partial snapshot replacement with REPLACE USING flows](<../flows_replace_using/_index.md>).
- **REPLACE WHERE condition**

  Defines the flow as a `REPLACE WHERE` flow, which recomputes and overwrites a targeted subset of the target table. On each update, all rows in the target table matching `condition` are deleted, the source query is recomputed for that same predicate range, and the results are inserted. Rows that don't match `condition` are left untouched. You don't need to add the predicate to the source query; the pipeline engine applies it automatically when reading from the source.

  `REPLACE WHERE` uses batch semantics, so the source query doesn't need to be a streaming query. `BY NAME` is required. `REPLACE WHERE` can't be combined with `ONCE`, `REPLACE USING`, or `AUTO CDC ... INTO`.

  For more information, see [Batch processing with REPLACE WHERE flows](<../flows_replace_where/_index.md>) and [REPLACE WHERE flows for standalone streaming tables](<../../09_Data_warehousing/flows_replace_where/_index.md>).
- **ONCE**

  Optionally define the flow as a one time flow, such as a backfill. Using `ONCE` changes the flow in two ways:

  - The source `query` or `create_auto_cdc_flow_spec` is not a streaming table.
  - The flow is run one time by default. If the pipeline is updated with a complete refresh, then the `ONCE` flow runs again to recreate the data.

  `ONCE` can't be used with `REPLACE USING`, which requires a streaming source.
