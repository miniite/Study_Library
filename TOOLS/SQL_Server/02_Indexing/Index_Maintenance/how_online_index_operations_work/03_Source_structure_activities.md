---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/how_online_index_operations_work/03_Source_structure_activities"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How online index operations work - Source structure activities

[← Online index activities](<02_Online_index_activities.md>) · [overview ↑](<_index.md>) · section 3/3 of [How online index operations work](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - How Online Index Operations Work
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the activities involving the source structures during each phase of the index operation and the corresponding locking strategy.

| Phase | Source activity | Source locks |
| --- | --- | --- |
| **Preparation**<br /><br />Short phase | System metadata preparation to create the new empty index structure.<br /><br />A snapshot of the table is defined. That is, row versioning is used to provide transaction-level read consistency.<br /><br />Concurrent user write operations on the source are blocked for a short period.<br /><br />No concurrent DDL operations are allowed except creating multiple nonclustered indexes. | Shared (`S`) on the table<sup>1</sup><br /><br />Intent shared (`IS`)<br /><br />Schema modification (`Sch-M`) object lock with the resource subtype `INDEX_OPERATION`<sup>2</sup> |
| **Build**<br /><br />Main phase | The data is scanned, sorted, merged, and inserted into the target using bulk load operations.<br /><br />Concurrent user `INSERT`, `UPDATE`, `DELETE`, and `MERGE` operations are applied to both the preexisting indexes and any new indexes being built. | Intent shared (`IS`)<br /><br />`Sch-M` object lock with the resource subtype `INDEX_OPERATION`<sup>2</sup> |
| **Final**<br /><br />Short phase | All uncommitted write transactions must complete before this phase starts. Depending on the acquired lock, all new user read or write transactions are blocked for a short period until this phase completes.<br /><br />System metadata is updated to replace the source with the target.<br /><br />The source is dropped if required, for example after rebuilding or dropping a clustered index. | `Sch-M` object lock with the resource subtype `INDEX_OPERATION`<sup>2</sup><br /><br /> Shared (`S`) on the table if creating a nonclustered index.<sup>1</sup><br /><br />`Sch-M` if any source structure (index or table) is dropped.<sup>1</sup> |

<sup>1</sup> The index operation waits for any uncommitted write transactions to complete before acquiring the `S` lock or the `Sch-M` lock on the table. If a long running query is taking place, the online index operation waits until the query has finished. Unless low priority locks are used, this might form a blocking chain.

<sup>2</sup> A `Sch-M` object lock with the resource subtype `INDEX_OPERATION` prevents the execution of concurrent data definition language (DDL) operations on the source and preexisting structures while the index operation is in progress. For example, this lock prevents concurrent rebuild of two indexes on the same table. Although this is a `Sch-M` lock, it doesn't prevent data manipulation statements.

The previous table shows a single shared (`S`) lock acquired during the build phase of an online index operation that involves a single index. When clustered and nonclustered indexes are built, or rebuilt, in a single online index operation (for example, during the initial clustered index creation on a table that contains one or more nonclustered indexes) two short-term `S` locks are acquired during the build phase followed by long-term intent shared (`IS`) locks. One `S` lock is acquired first for the clustered index creation. When the clustered index is created, a second short-term `S` lock is acquired for creating the nonclustered indexes. After the nonclustered indexes are created, the `S` lock is downgraded to an `IS` lock until the final phase of the online index operation.

For more information about how locks are used and how you can manage them, see [WAIT_AT_LOW_PRIORITY with online index operations](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>).

### Target structure activities

The following table lists the activities that involve the target structure during each phase of the index operation and the corresponding locking strategy.

| Phase | Target activity | Target locks |
| --- | --- | --- |
| **Preparation** | New index is created and set to write-only. | Intent shared (`IS`) |
| **Build** | Data is inserted from source.<br /><br />User modifications (inserts, updates, deletes) applied to the source are also applied to target.<br /><br />This activity is transparent to the user.| Intent shared (`IS`) |
| **Final** | Index metadata is updated.<br /><br />Index is set to the read/write status.| Shared (`S`) or schema modification (`Sch-M`) |

The target isn't accessed by user queries until the index operation is completed.

After the preparation or final phase is complete, query plans that are stored in the plan cache might be invalidated.

The lifetime of a cursor declared on a table that is involved in an online index operation is limited by the online index phases. Update cursors are invalidated at each phase. Read-only cursors are invalidated only after the final phase.

## Related content

- [Perform index operations online](<../perform_index_operations_online.md>)
- [Guidelines for online index operations](<../guidelines_for_online_index_operations/_index.md>)
- [ALTER TABLE index options](<../../Index_DDL_Reference/alter_table_index_option_transact_sql/02_Arguments.md#arguments>)
