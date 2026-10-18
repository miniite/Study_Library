---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance/02_How_it_works"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tempdb space resource governance - How it works

[← Get started with resource governor + Set limits on tempdb space consumption](<01_Get_started_with_resource_governor.md>) · [Best practices for tempdb space resource governance →](<03_Best_practices_for_tempdb_space_re.md>) · section 2/5 of [Tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use Resource Governor to prevent runaway workloads from consuming a large amount of space in tempdb.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes `tempdb` space resource governance in detail.

- As data pages in `tempdb` are allocated and deallocated, resource governor keeps the accounting of the `tempdb` space consumed by each workload group.

  If resource governor is enabled and a `tempdb` space consumption limit is set for a workload group, and a request (a query) running in the workload group attempts to bring the total `tempdb` space consumption by the group above the limit, the request is aborted with error 1138, severity 17:

  ```output
  Could not allocate a new page for database 'tempdb' because that
  would exceed the limit set for workload group 'workload-group-name'".
  ```

    When a request is aborted with error 1138, the value in the `total_tempdb_data_limit_violation_count` column of the [sys.dm_resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-resource-governor-workload-groups-transact-sql) dynamic management view (DMV) is incremented by one, and the `tempdb_data_workload_group_limit_reached` extended event fires.
- Resource governor keeps track of all `tempdb` usage that can be attributed to a workload group, including temporary tables, variables (including table variables), table-valued parameters, nontemporary tables, cursors, and `tempdb` usage during query processing, such as spools, spills, worktables, and workfiles.

    Space consumption for global temporary tables and nontemporary tables in `tempdb` is accounted under the workload group that inserts the first row into the table, even if sessions in other workload groups add, modify, or remove rows in the same table.
- The configured `tempdb` consumption limits for each workload group are exposed in the [sys.resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-resource-governor-workload-groups-transact-sql) catalog view, in the `group_max_tempdb_data_mb` and `group_max_tempdb_data_percent` columns.

    The current consumption and the peak consumption of `tempdb` space by a workload group are exposed in the [sys.dm_resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-resource-governor-workload-groups-transact-sql) DMV, in the `tempdb_data_space_kb` and `peak_tempdb_data_space_kb` columns respectively.

    > **Tip**
    > `tempdb_data_space_kb` and `peak_tempdb_data_space_kb` columns in [sys.dm_resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-resource-governor-workload-groups-transact-sql) are maintained even if no limits on `tempdb` space consumption are set.
    >
    > You can create the classifier function and workload groups without setting any limits initially. Monitor `tempdb` usage by each group over time to establish representative usage patterns, and then set limits as required.

- `tempdb` usage by the version stores, including the persistent version store (PVS) when [accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts) is enabled in `tempdb`, isn't governed because row versions might be used by requests in multiple workload groups.
- Space consumption in `tempdb` is accounted as the number of 8-KB data pages used. Even if a page isn't filled with data fully, it adds 8 KB to the `tempdb` consumption by a workload group.
- `tempdb` space accounting is maintained for the lifetime of a workload group. If a workload group is dropped while global temporary tables or nontemporary tables with the data accounted to this workload group remain in `tempdb`, the space used by these tables isn't accounted under any other workload group.
- `tempdb` space resource governance controls the space in `tempdb` data files, but not disk space on the underlying volumes. Unless you pre-grow `tempdb` data files to their intended sizes, the space on the volumes where `tempdb` is located might be consumed by other files. If there is no remaining space for `tempdb` data files to grow, then `tempdb` might run out of space before any workload group limit on `tempdb` space consumption is reached.
- Space resource governance in `tempdb` applies to data files but not the transaction log file. To ensure that the transaction log in `tempdb` doesn't consume a large amount of space, enable [ADR](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts) in `tempdb`.

### Differences with session-level space tracking

The [sys.dm_db_session_space_usage](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-session-space-usage-transact-sql) DMV provides `tempdb` space allocation and deallocation statistics for each session. Even if there's only one session in a workload group, space usage statistics from this DMV might not match exactly the statistics from the [sys.dm_resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-resource-governor-workload-groups-transact-sql) view, for the following reasons:

- Unlike `sys.dm_resource_governor_workload_groups`, `sys.dm_db_session_space_usage`:
    - Doesn't reflect `tempdb` space usage by the currently running tasks. Statistics in `sys.dm_db_session_space_usage` are updated when a task completes. Statistics in `sys.dm_resource_governor_workload_groups` are updated continuously.
  - Doesn't track index allocation map (IAM) pages. For more information, see [Page and extent architecture guide](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>).
- After rows are deleted, or when a table, index, or partition is dropped or truncated, the database engine deallocates the data pages. The deallocation might be synchronous or performed by an asynchronous background process. `sys.dm_resource_governor_workload_groups` reflects these page deallocations as they occur, even if the session that caused these deallocations was closed and is no longer present in `sys.dm_db_session_space_usage`.
