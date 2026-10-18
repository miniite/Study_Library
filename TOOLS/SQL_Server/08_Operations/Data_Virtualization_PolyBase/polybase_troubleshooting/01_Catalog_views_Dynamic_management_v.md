---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshooting/01_Catalog_views_Dynamic_management_v"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot PolyBase - Catalog views + Dynamic management views

[← overview](<_index.md>) · [Monitor PolyBase queries using DMVs →](<02_Monitor_PolyBase_queries_using_DMV.md>) · section 1/5 of [Monitor and troubleshoot PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - To troubleshoot PolyBase, use these views and DMVs. View PolyBase query plan, monitor nodes in a PolyBase group, and set up Hadoop name node high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Catalog views

Use the catalog views listed here to manage PolyBase operations.

|View|Description|  
|-|-|  
|[sys.external_tables (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-external-tables-transact-sql)|Identifies external tables.|  
|[sys.external_data_sources (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-external-data-sources-transact-sql)|Identifies external data sources.|  
|[sys.external_file_formats (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-external-file-formats-transact-sql)|Identifies external file formats.|

:::column:::
        [sys.dm_exec_compute_node_errors (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-node-errors-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_compute_node_status (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-node-status-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_compute_nodes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-nodes-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_distributed_request_steps (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-distributed-request-steps-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_distributed_requests (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-distributed-requests-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_distributed_sql_requests (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-distributed-sql-requests-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_dms_services (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-dms-services-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_dms_workers (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-dms-workers-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_external_operations (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-external-operations-transact-sql)
    :::column-end:::
    :::column:::
        [sys.dm_exec_external_work (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-external-work-transact-sql)
    :::column-end:::
    :::column:::
    :::column-end:::
    :::column:::
    :::column-end:::

PolyBase queries are broken into a series of steps within `sys.dm_exec_distributed_request_steps`. The following table provides a mapping from the step name to the associated DMV.

|PolyBase Step|Associated DMV|  
|-|-|
|`HadoopJobOperation` | `sys.dm_exec_external_operations`|
|`RandomIdOperation` | `sys.dm_exec_distributed_request_steps`|
|`HadoopRoundRobinOperation` | `sys.dm_exec_dms_workers`|
|`StreamingReturnOperation` | `sys.dm_exec_dms_workers`|
|`OnOperation` | `sys.dm_exec_distributed_sql_requests` |
