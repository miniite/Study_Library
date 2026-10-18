---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_walkthrough/05_Resource_governor_best_practices"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Resource governor configuration examples and best practices - Resource governor best practices

[← Monitor resource governor using system views](<04_Monitor_resource_governor_using_sy.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Tutorial: Resource governor configuration examples and best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use examples to learn how to create and validate resource governor configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Configure Dedicated Administrator Connection (DAC), and learn how to use it. For more information, see [Diagnostic connection for database administrators](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/diagnostic-connection-for-database-administrators). If your resource governor configuration malfunctions, you can use DAC to troubleshoot it or to [disable resource governor](<../disable_resource_governor.md>).
- When configuring resource pools, be careful specifying large values for `MIN_CPU_PERCENT`, `MIN_MEMORY_PERCENT`, and `MIN_IOPS_PER_VOLUME`. A `MIN` configuration setting reserves resources for a resource pool and makes them unavailable to other resource pools, including the `default` pool. For more information, see [Create a resource pool](<../create_a_resource_pool.md>).
- Similarly, be careful specifying very small values for `MAX_CPU_PERCENT` and `CAP_CPU_PERCENT`, or setting `MAX_IOPS_PER_VOLUME` to a much smaller value than the I/O subsystem can provide. A strongly constrained workload that uses shared resources can affect other workloads using the same resources. For example, a CPU-constrained query can hold locks for longer and cause long blocking chains. An I/O-constrained workload can hold latches on shared [system pages](<../../../01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/03_System_pages.md#system-pages>) for longer, resulting in latch timeouts for other workloads.
- The classifier function extends login processing time. Avoid complex logic and long-running or resource-intensive queries in the classifier, particularly if queries use large tables. An overly complex function can cause login delays or connection timeouts.
- If you need to use a table in the classifier, and the table is small and mostly static, consider using a [table-valued constructor](https://learn.microsoft.com/en-us/sql/t-sql/queries/table-value-constructor-transact-sql) instead, as shown in an [example](#TableValuedConstructorInClassifier) earlier in this article.
- Avoid using a frequently modified table in the classifier. That increases the risk of blocking that can delay logins and cause connection timeouts. The following workarounds can mitigate the risk, however they have downsides, including the risk of incorrect classification:
    - Consider using the `NOLOCK` table hint, or the equivalent `READUNCOMMITTED` hint. For more information, see [READUNCOMMITTED](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table#readuncommitted).
    - Consider using the `LOCK_TIMEOUT` setting at the start of the classifier function, setting it to a low value such as 1,000 milliseconds. For more information, see [SET LOCK_TIMEOUT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-lock-timeout-transact-sql).
- If you execute `ALTER RESOURCE GOVERNOR RECONFIGURE` after deleting an unused resource pool on a machine with a large amount of memory, the command might take a long time. If a classifier function is in effect before reconfiguration starts, new connection attempts made during that time might time out.

    If you delete an unused resource pool, we recommend that you reconfigure resource governor during a maintenance window or a period of low activity.
- You can't modify a classifier function while it is referenced in the resource governor configuration. However, you can modify the configuration to use a different classifier function. If you want to make changes to the classifier, consider creating a pair of classifier functions. For example, you might create `dbo.rg_classifier_A()` and `dbo.rg_classifier_B()`. When a change to the classifier logic is needed, follow these steps:
    1. Use the [ALTER FUNCTION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-function-transact-sql) statement to make the changes in the function *not* currently used in the resource governor configuration.
    1. Use the [ALTER RESOURCE GOVERNOR](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql) statement to make the modified classifier active, and then reconfigure resource governor. For example:
        ```sql
        ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = dbo.rg_classifier_B);
        ALTER RESOURCE GOVERNOR RECONFIGURE;
        ```
    1. If a change is needed again, follow the same steps using the other function (`dbo.rg_classifier_A()`).
- Resource governor configuration is stored in the `master` database. Make sure to periodically back up `master`, and know how to restore it. For more information, see [Back up and restore: System databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-system-databases-sql-server). Because there are limitations around restoring `master`, we recommend that you also save a copy of resource governor configuration scripts separately. You can recreate resource governor configuration from scripts if the `master` database needs to be rebuilt.
