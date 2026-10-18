---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_walkthrough/03_Use_multiple_resource_pools_and_wo"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Resource governor configuration examples and best practices - Use multiple resource pools and workload groups

[← Use a user-defined workload group](<02_Use_a_user_defined_workload_group.md>) · [Monitor resource governor using system views →](<04_Monitor_resource_governor_using_sy.md>) · section 3/6 of [Tutorial: Resource governor configuration examples and best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use examples to learn how to create and validate resource governor configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example uses resource governor to classify sessions from an order processing application into different workload groups and resource pools depending on the time of day. This configuration allocates more resources to the application during peak processing times, and limits its resources during off hours. The example assumes that the application doesn't use long-running sessions.

1. Create two resource pools for peak hours and off hours processing.

    - The `peak_hours_pool` pool guarantees (reserves) a minimum of 20% of average CPU bandwidth via `MIN_CPU_PERCENT`, and doesn't limit CPU bandwidth by setting `MAX_CPU_PERCENT` to `100`.
    - The `off_hours_pool` pool doesn't reserve any CPU bandwidth by setting `MIN_CPU_PERCENT` to `0`, but limits CPU bandwidth to 50% when CPU contention is present by setting `MAX_CPU_PERCENT` to `50`.

    ```sql
    CREATE RESOURCE POOL peak_hours_pool
    WITH (
         MIN_CPU_PERCENT = 20,
         MAX_CPU_PERCENT = 100
         );

    CREATE RESOURCE POOL off_hours_pool
    WITH (
         MIN_CPU_PERCENT = 0,
         MAX_CPU_PERCENT = 50
         );
    ```

    Resource pools can reserve and limit system resources such as CPU, memory, and I/O. For more information, see [CREATE RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql).

1. Create two workload groups, one for each resource pool respectively.

    - The `peak_hours_group` doesn't limit the number of concurrent requests by setting `GROUP_MAX_REQUESTS` to the default value of `0`.
    - The `off_hours_group` limits the number of concurrent requests across all sessions classified into this group, by setting `GROUP_MAX_REQUESTS` to `200`.

    ```sql
    CREATE WORKLOAD GROUP peak_hours_group
    WITH (
         GROUP_MAX_REQUESTS = 0
         )
    USING peak_hours_pool;

    CREATE WORKLOAD GROUP off_hours_group
    WITH (
         GROUP_MAX_REQUESTS = 200
         )
    USING off_hours_pool;
    ```

    Workload groups define policies such as the maximum number of requests, the maximum degree of parallelism, and the maximum memory grant size. For more information, see [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql).

1. Create and populate a table that defines the peak and off hours time intervals.
    
    - Each row in the table defines the start and end time of the interval, and the name of the workload group to use during the interval.
    - The start and end time of each interval is inclusive.
    - The table is created in the `master` database so that it can be used in a schema-bound classifier function.

    ```sql
    USE master;
    GO

    CREATE TABLE dbo.workload_interval
    (
    workload_group_name sysname NOT NULL,
    start_time time(7) NOT NULL,
    end_time time(7) NOT NULL,
    CONSTRAINT pk_workload_interval PRIMARY KEY (start_time, workload_group_name),
    CONSTRAINT ak_workload_interval_1 UNIQUE (end_time, workload_group_name),
    CONSTRAINT ck_workload_interval_1 CHECK (start_time < end_time)
    );
    GO

    INSERT INTO dbo.workload_interval
    VALUES (N'off_hours_group', '00:00', '06:29:59.9999999'),
           (N'peak_hours_group', '06:30', '18:29:59.9999999'),
           (N'off_hours_group', '18:30', '23:59:59.9999999');
    ```

1. Create the classifier function.

    - The data in the table is expected to have a single matching row for any given time of day. If the data violates that rule, the function returns `default` as the workload group name.
    - The following example function also returns `default` if the application name returned by the built-in [APP_NAME()](https://learn.microsoft.com/en-us/sql/t-sql/functions/app-name-transact-sql) function is anything other than `order_processing`.
    
    ```sql
    USE master;
    GO

    CREATE OR ALTER FUNCTION dbo.rg_classifier()
    RETURNS sysname
    WITH SCHEMABINDING
    AS
    BEGIN

    DECLARE @WorkloadGroupName sysname = N'default';

    SELECT @WorkloadGroupName = workload_group_name
    FROM dbo.workload_interval
    WHERE APP_NAME() = N'order_processing'
          AND
          CAST(GETDATE() AS time(7)) BETWEEN start_time AND end_time;

    IF @@ROWCOUNT > 1
        SELECT @WorkloadGroupName = N'default';

    RETURN @WorkloadGroupName;

    END;
    GO
    ```

1. <a id="TableValuedConstructorInClassifier"></a>This is an optional step. Instead of creating a table in the `master` database, you can use a [table-valued constructor](https://learn.microsoft.com/en-us/sql/t-sql/queries/table-value-constructor-transact-sql) to define the time intervals directly in the classifier function. This is the recommended approach when data size is small and the classifier function criteria isn't changed frequently. Here is an example of the same classifier that uses a table-valued constructor instead of a table in `master`.

    ```sql
    USE master;
    GO

    CREATE OR ALTER FUNCTION dbo.rg_classifier()
    RETURNS sysname
    WITH SCHEMABINDING
    AS
    BEGIN

    DECLARE @WorkloadGroupName sysname = N'default';

    SELECT @WorkloadGroupName = workload_group_name
    FROM (
         VALUES (CAST(N'off_hours_group' AS sysname),  CAST('00:00' AS time(7)), CAST('06:29:59.9999999' AS time(7))),
                (CAST(N'peak_hours_group' AS sysname), CAST('06:30' AS time(7)), CAST('18:29:59.9999999' AS time(7))),
                (CAST(N'off_hours_group' AS sysname),  CAST('18:30' AS time(7)), CAST('23:59:59.9999999'AS time(7)))
         ) AS wg (workload_group_name, start_time, end_time)
    WHERE APP_NAME() = N'order_processing'
          AND
          CAST(GETDATE() AS time(7)) BETWEEN start_time AND end_time;

    IF @@ROWCOUNT > 1
        SELECT @WorkloadGroupName = N'default';

    RETURN @WorkloadGroupName;

    END;
    GO
    ```

1. Modify resource governor configuration to make our configuration effective, and enable resource governor.

    ```sql
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = dbo.rg_classifier);
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ```

1. Validate that resource governor is enabled, is using the specified classifier function, and that the classifier function works as expected using similar steps as in the [previous example](#ValidateRg). This time, we enter `App=order_processing` on the **Additional Connection Parameters** tab in the SSMS connect dialog to match the application name in the classifier function. Execute the following query to determine the application name, workload group, resource pool, and the CPU reservation and limit for the current session:

    ```sql
    SELECT s.program_name AS application_name,
           wg.name AS workload_group_name,
           wg.group_max_requests,
           rp.name AS resource_pool_name,
           rp.min_cpu_percent,
           rp.max_cpu_percent
    FROM sys.dm_exec_sessions AS s
    INNER JOIN sys.resource_governor_workload_groups AS wg
    ON s.group_id = wg.group_id
    INNER JOIN sys.resource_governor_resource_pools AS rp
    ON wg.pool_id = rp.pool_id
    WHERE s.session_id = @@SPID;
    ```

    The results depend on the time of day. For example, if the current time is 14:30, the result shows that `peak_hours_group` and `peak_hours_pool` are used:

    ```output
    application_name    workload_group_name     group_max_requests      resource_pool_name      min_cpu_percent     max_cpu_percent
    -----------------   --------------------    ------------------      -------------------     ---------------     ---------------
    order_processing    peak_hours_group        0                       peak_hours_pool         20                  100
    ```

1. To revert to the initial configuration of this example, disconnect all sessions using the `peak_hours_group` and `off_hours_group` workload groups, and execute the following T-SQL script. The script includes the following steps:
   1. Disable resource governor so that the classifier function can be dropped.
   1. Drop the workload groups. This requires that no sessions are using these workload groups.
   1. Once the workload groups are dropped, drop the resource pools.
   1. Reconfigure resource governor to reload the effective configuration without the classifier function and user-defined workload groups and resource pools. This enables resource governor.
   1. Disable resource governor to revert to the initial configuration.
   
    ```sql
    /* Disable resource governor so that the classifier function can be dropped. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = NULL);
    DROP FUNCTION IF EXISTS dbo.rg_classifier;
    DROP TABLE IF EXISTS dbo.workload_interval;

    /* Drop the workload groups. This requires that no sessions are using these workload groups. */
    DROP WORKLOAD GROUP peak_hours_group;
    DROP WORKLOAD GROUP off_hours_group;

    /* Once the workload groups are dropped, drop the resource pools. */
    DROP RESOURCE POOL peak_hours_pool;
    DROP RESOURCE POOL off_hours_pool;

    /* Reconfigure resource governor to reload the effective configuration without the classifier function and user-defined workload groups and resource pools. This enables resource governor. */
    ALTER RESOURCE GOVERNOR RECONFIGURE;

    /* Disable resource governor to revert to the initial configuration. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ```
