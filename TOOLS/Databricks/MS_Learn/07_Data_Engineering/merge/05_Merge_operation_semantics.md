---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/merge/05_Merge_operation_semantics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/merge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upsert into a Delta Lake table using merge - Merge operation semantics

[← Modify all unmatched rows using merge](<04_Modify_all_unmatched_rows_using_me.md>) · [Data deduplication when writing into Delta Lake tables →](<06_Data_deduplication_when_writing_in.md>) · section 5/7 of [Upsert into a Delta Lake table using merge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Upsert data into a Delta Lake table using merge on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/merge](https://learn.microsoft.com/en-us/azure/databricks/delta/merge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following is a detailed description of the `merge` programmatic operation semantics.

- There can be any number of `whenMatched` and `whenNotMatched` clauses.
- `whenMatched` clauses are executed when a source row matches a target table row based on the match condition. These clauses have the following semantics.

  - `whenMatched` clauses can have at most one `update` and one `delete` action. The `update` action in `merge` only updates the specified columns (similar to the `update` [operation](<../../21_Tables/tutorial/_index.md>)) of the matched target row. The `delete` action deletes the matched row.
  - Each `whenMatched` clause can have an optional condition. If this clause condition exists, the `update` or `delete` action is executed for any matching source-target row pair only when the clause condition is true.
  - If there are multiple `whenMatched` clauses, then they are evaluated in the order they are specified. All `whenMatched` clauses, except the last one, must have conditions.
  - If none of the `whenMatched` conditions evaluate to true for a source and target row pair that matches the merge condition, then the target row is left unchanged.
  - To update all the columns of the target Delta Lake table with the corresponding columns of the source dataset, use `whenMatched(...).updateAll()`. This is equivalent to:

    ```scala
    whenMatched(...).updateExpr(Map("col1" -> "source.col1", "col2" -> "source.col2", ...))
    ```

    for all the columns of the target Delta Lake table. Therefore, this action assumes that the source table has the same columns as those in the target table, otherwise the query throws an analysis error.

    Note

    This behavior changes when automatic schema evolution is enabled. See [automatic schema evolution](<../../21_Tables/update_schema/_index.md>) for details.
- `whenNotMatched` clauses are executed when a source row does not match any target row based on the match condition. These clauses have the following semantics.

  - `whenNotMatched` clauses can have only the `insert` action. The new row is generated based on the specified column and corresponding expressions. You do not need to specify all the columns in the target table. For unspecified target columns, `NULL` is inserted.
  - Each `whenNotMatched` clause can have an optional condition. If the clause condition is present, a source row is inserted only if that condition is true for that row. Otherwise, the source column is ignored.
  - If there are multiple `whenNotMatched` clauses, then they are evaluated in the order they are specified. All `whenNotMatched` clauses, except the last one, must have conditions.
  - To insert all the columns of the target Delta Lake table with the corresponding columns of the source dataset, use `whenNotMatched(...).insertAll()`. This is equivalent to:

    ```scala
    whenNotMatched(...).insertExpr(Map("col1" -> "source.col1", "col2" -> "source.col2", ...))
    ```

    for all the columns of the target Delta Lake table. Therefore, this action assumes that the source table has the same columns as those in the target table, otherwise the query throws an analysis error.

    Note

    This behavior changes when automatic schema evolution is enabled. See [automatic schema evolution](<../../21_Tables/update_schema/_index.md>) for details.
- `whenNotMatchedBySource` clauses are executed when a target row does not match any source row based on the merge condition. These clauses have the following semantics.

  - `whenNotMatchedBySource` clauses can specify `delete` and `update` actions.
  - Each `whenNotMatchedBySource` clause can have an optional condition. If the clause condition is present, a target row is modified only if that condition is true for that row. Otherwise, the target row is left unchanged.
  - If there are multiple `whenNotMatchedBySource` clauses, then they are evaluated in the order they are specified. All `whenNotMatchedBySource` clauses, except the last one, must have conditions.
  - By definition, `whenNotMatchedBySource` clauses do not have a source row to pull column values from, and so source columns can't be referenced. For each column to be modified, you can either specify a literal or perform an action on the target column, such as `SET target.deleted_count = target.deleted_count + 1`.

Important

- A `merge` operation can fail if multiple rows of the source dataset match and the merge attempts to update the same rows of the target Delta Lake table. According to the SQL semantics of merge, such an update operation is ambiguous as it is unclear which source row should be used to update the matched target row. You can preprocess the source table to eliminate the possibility of multiple matches.
- You can apply a SQL `MERGE` operation on a SQL VIEW only if the view has been defined as `CREATE VIEW viewName AS SELECT * FROM deltaTable`.
