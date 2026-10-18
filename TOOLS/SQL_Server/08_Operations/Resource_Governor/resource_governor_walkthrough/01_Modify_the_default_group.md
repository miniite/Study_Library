---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_walkthrough/01_Modify_the_default_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Resource governor configuration examples and best practices - Modify the default group

[← overview](<_index.md>) · [Use a user-defined workload group →](<02_Use_a_user_defined_workload_group.md>) · section 1/6 of [Tutorial: Resource governor configuration examples and best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use examples to learn how to create and validate resource governor configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example uses resource governor to limit the maximum size of a memory grant for all user queries. This is done by reducing the `REQUEST_MAX_MEMORY_GRANT_PERCENT` setting for the `default` workload group from the default 25% to 10%. The example does not use a [classifier function](<../resource_governor_classifier_function/_index.md>). This means that login processing is not affected and all user sessions continue to be classified in the `default` workload group.

You might need to limit the size of memory grants if queries are waiting for memory because other queries reserved too much memory. For more information, see [Troubleshoot slow performance or low memory issues caused by memory grants in SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-memory-grant-issues).

1. Modify the default workload group.
    ```sql
    ALTER WORKLOAD GROUP [default] WITH (REQUEST_MAX_MEMORY_GRANT_PERCENT = 10);
    ```
1. Enable resource governor to make our configuration effective.

    ```sql
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ```

1. Validate the new setting, including the new maximum size of a memory grant.
    ```sql
    SELECT group_id,
           wg.name AS workload_group_name,
           rp.name AS resource_pool_name,
           wg.request_max_memory_grant_percent_numeric AS request_max_memory_grant_percent,
           rp.max_memory_kb * wg.request_max_memory_grant_percent_numeric AS request_max_memory_grant_size_kb
    FROM sys.resource_governor_workload_groups AS wg
    INNER JOIN sys.dm_resource_governor_resource_pools AS rp
    ON wg.pool_id = rp.pool_id;
    ```
1. To revert to the initial configuration, execute the following script:
    ```sql
    ALTER WORKLOAD GROUP [default] WITH (REQUEST_MAX_MEMORY_GRANT_PERCENT = 25);
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ALTER RESOURCE GOVERNOR DISABLE;
    ```
