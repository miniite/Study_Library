---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/disk_space_requirements_for_index_ddl_operati"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/disk-space-requirements-for-index-ddl-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disk space requirements for index DDL operations

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/disk-space-requirements-for-index-ddl-operations)

<!-- explainer:start -->
> **From Microsoft Learn** - Disk Space Requirements for Index DDL Operations
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/disk-space-requirements-for-index-ddl-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/disk-space-requirements-for-index-ddl-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Disk space is an important consideration when you create, rebuild, or drop indexes. Inadequate disk space can degrade performance or even cause the index operation to fail. This article provides general information that can help you determine the amount of disk space required for index data definition language (DDL) operations.

## Index operations that require no additional disk space

The following index operations require no additional disk space:

- `ALTER INDEX REORGANIZE`; however, log space is required.

- `DROP INDEX` when you're dropping a nonclustered index.

- `DROP INDEX` when you're dropping a clustered index offline without specifying the `MOVE TO` clause and nonclustered indexes don't exist.

- `CREATE TABLE` (`PRIMARY KEY` or `UNIQUE` constraints)

## Index operations that require additional disk space

All other index DDL operations require additional temporary disk space to use during the operation, and permanent disk space to store the new index structure or structures.

When a new index structure is created, disk space for both the old (source) and new (target) structures is required in their appropriate files and filegroups. The old structure isn't deallocated until the index creation transaction commits.

The following index DDL operations create new index structures and require additional disk space:

- `CREATE INDEX`
- `CREATE INDEX WITH DROP_EXISTING`
- `ALTER INDEX REBUILD`
- `ALTER TABLE ADD CONSTRAINT` (`PRIMARY KEY` or `UNIQUE`)
- `ALTER TABLE DROP CONSTRAINT` (`PRIMARY KEY` or `UNIQUE`) when the constraint is based on a clustered index
- `DROP INDEX MOVE TO` (Applies only to clustered indexes.)

## Temporary disk space for sorting

Besides the disk space required for the source and target structures, temporary disk space is required for sorting, unless the query optimizer finds an execution plan that doesn't require sorting.

If sorting is required, sorting occurs one new index at a time. For example, when you rebuild a clustered index and associated nonclustered indexes within a single statement, the indexes are sorted one after the other. Therefore, the additional temporary disk space that is required for sorting only has to be as large as the largest index in the operation. This is almost always the clustered index.

If the `SORT_IN_TEMPDB` option is set to `ON`, the largest index must fit into `tempdb`. Although this option increases the amount of temporary disk space that is used to create an index, it might reduce the time that is required to create an index when `tempdb` is on a set of disks different from the user database.

If `SORT_IN_TEMPDB` is set to `OFF` (the default) each index, including partitioned indexes, is sorted in its destination disk space; and only the disk space for the new index structures is required.

For an example of calculating disk space, see [Index disk space example](<index_disk_space_example.md>).

## Temporary disk space for online index operations

When you perform index operations online, additional temporary disk space is required.

If a clustered index is created, rebuilt, or dropped online, a temporary nonclustered index is created to map old bookmarks to new bookmarks. If the `SORT_IN_TEMPDB` option is set to `ON`, this temporary index is created in `tempdb`. If `SORT_IN_TEMPDB` is set to `OFF`, the same filegroup or partition scheme as the target index is used. The temporary mapping index contains one record for each row in the table, and its contents is the union of the old and new bookmark columns, including uniqueifiers and record identifiers and including only a single copy of any column used in both bookmarks. For more information about online index operations, see [Perform index operations online](<perform_index_operations_online.md>).

> **Note**
> The `SORT_IN_TEMPDB` option can't be set for `DROP INDEX` statements. The temporary mapping index is always created in the same filegroup or partition scheme as the target index.

Online index operations use row versioning to isolate the index operation from the effects of modifications made by other transactions. This avoids the need for requesting share locks on rows that have been read. Concurrent user update and delete operations during online index operations require space for version records in `tempdb`. For more information, see [Perform index operations online](<perform_index_operations_online.md>) .

## Related tasks

- [Index disk space example](<index_disk_space_example.md>)
- [Transaction log disk space for index operations](<transaction_log_disk_space_for_index_operatio.md>)
- [Estimate the size of a table](https://learn.microsoft.com/en-us/sql/relational-databases/databases/estimate-the-size-of-a-table)
- [Estimate the size of a clustered index](https://learn.microsoft.com/en-us/sql/relational-databases/databases/estimate-the-size-of-a-clustered-index)
- [Estimate the size of a nonclustered index](https://learn.microsoft.com/en-us/sql/relational-databases/databases/estimate-the-size-of-a-nonclustered-index)
- [Estimate the size of a heap](https://learn.microsoft.com/en-us/sql/relational-databases/databases/estimate-the-size-of-a-heap)

## Related content

- [CREATE INDEX (Transact-SQL)](<../Index_DDL_Reference/create_index_transact_sql/_index.md>)
- [ALTER INDEX (Transact-SQL)](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>)
- [DROP INDEX (Transact-SQL)](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>)
- [Specify fill factor for an index](<../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>)
- [Optimize index maintenance to improve query performance and reduce resource consumption](<reorganize_and_rebuild_indexes/_index.md>)
