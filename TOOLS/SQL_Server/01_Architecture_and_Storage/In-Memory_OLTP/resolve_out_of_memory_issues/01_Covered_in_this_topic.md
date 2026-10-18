---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/resolve_out_of_memory_issues/01_Covered_in_this_topic"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resolve Out Of Memory issues - Covered in this topic

[← overview](<_index.md>) · [Resolve database restore failures due to OOM →](<02_Resolve_database_restore_failures.md>) · section 1/5 of [Resolve Out Of Memory issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about out-of-memory situations in SQL Server In-Memory OLTP, how to restore and resolve impacts, resolve page allocation failures, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

|Topic|Overview|  
|-----------|--------------|  
|[Resolve database restore failures due to OOM](#bkmk_resolveRecoveryFailures)|What to do if you get the error message, "Restore operation failed for database '*\<databaseName>*' due to insufficient memory in the resource pool '*\<resourcePoolName>*'."|  
|[Resolve impact of low memory or OOM conditions on the workload](#bkmk_recoverFromOOM)|What to do if you find low memory issues are negatively affecting performance.|  
|[Resolve page allocation failures due to insufficient memory when sufficient memory is available](#bkmk_PageAllocFailure)|What to do if you get the error message, "Disallowing page allocations for database '*\<databaseName>*' due to insufficient memory in the resource pool '*\<resourcePoolName>*'. ..." when available memory is sufficient for the operation.|
|[Best Practices using In-Memory OLTP in a VM environment](#bkmk_VMs)|What to keep in mind when using In-Memory OLTP in a virtualized environment.|
