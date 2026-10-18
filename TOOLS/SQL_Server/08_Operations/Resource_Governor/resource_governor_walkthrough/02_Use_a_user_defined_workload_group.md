---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_walkthrough/02_Use_a_user_defined_workload_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Resource governor configuration examples and best practices - Use a user-defined workload group

[← Modify the default group](<01_Modify_the_default_group.md>) · [Use multiple resource pools and workload groups →](<03_Use_multiple_resource_pools_and_wo.md>) · section 2/6 of [Tutorial: Resource governor configuration examples and best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use examples to learn how to create and validate resource governor configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example uses resource governor to ensure that all requests on sessions with a specific application name don't execute with the degree of parallelism (DOP) higher than four. This is done by classifying sessions into a workload group with the `MAX_DOP` setting set to 4.

For more information about configuring the maximum degree of parallelism, see [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option).

1. Create a workload group that limits DOP. The group uses the `default` resource pool because we only want to limit DOP for a specific application, but not reserve or limit CPU, memory, or I/O resources.

    ```sql
    CREATE WORKLOAD GROUP limit_dop
    WITH (
         MAX_DOP = 4
         )
    USING [default];
    ```

1. Create the classifier function. The function uses the built-in [APP_NAME()](https://learn.microsoft.com/en-us/sql/t-sql/functions/app-name-transact-sql) function to determine the application name specified in the client connection string. If the application name is set to `limited_dop_application`, the function returns the name of the workload group that limits DOP. Otherwise, the function returns `default` as the workload group name.
    ```sql
    USE master;
    GO

    CREATE FUNCTION dbo.rg_classifier()
    RETURNS sysname
    WITH SCHEMABINDING
    AS
    BEGIN

    DECLARE @WorkloadGroupName sysname = N'default';

    IF APP_NAME() = N'limited_dop_application'
        SELECT @WorkloadGroupName = N'limit_dop';

    RETURN @WorkloadGroupName;

    END;
    GO
    ```

1. Modify resource governor configuration to make our configuration effective, and enable resource governor.
    ```sql
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = dbo.rg_classifier);
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ```

1. <a id="ValidateRg"></a> Query [sys.resource_governor_configuration](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-resource-governor-configuration-transact-sql) to validate that resource governor is enabled and is using the classifier function we created.

    ```sql
    SELECT OBJECT_SCHEMA_NAME(classifier_function_id) AS classifier_schema_name,
           OBJECT_NAME(classifier_function_id) AS classifier_object_name,
           is_enabled
    FROM sys.resource_governor_configuration;
    ```

    ```output
    classifier_schema_name      classifier_object_name      is_enabled
    ----------------------      ----------------------      ----------
    dbo                         rg_classifier               1
    ```

1. Validate that sessions with a specific application name are classified into the `limit_dop` workload group, while other sessions continue to be classified in the `default` workload group. We'll use a query that uses [sys.dm_exec_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-sessions-transact-sql) and [sys.resource_governor_workload_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-resource-governor-workload-groups-transact-sql) system views to return the application name and workload group name for the current session.
    1. In SQL Server Management Studio (SSMS), select **File** on the main menu, **New**, **Database Engine Query**.
    1. In the **Connect to Database Engine** dialog, specify the same Database Engine instance where you created the workload group and the classifier function. Select the **Additional Connection Parameters** tab, and enter `App=limited_dop_application`. This makes SSMS use `limited_dop_application` as the application name when connecting to the instance.
    1. Select **Connect** to open a new connection.
    1. In the same query window, execute the following query:
        ```sql
        SELECT s.program_name AS application_name,
               wg.name AS workload_group_name,
               wg.max_dop
        FROM sys.dm_exec_sessions AS s
        INNER JOIN sys.resource_governor_workload_groups AS wg
        ON s.group_id = wg.group_id
        WHERE s.session_id = @@SPID;
        ```

        You should see the following output, showing that the session was classified into the `limit_dop` workload group with the maximum DOP set to four:
        ```output
        application_name            workload_group_name     max_dop
        ----------------            -------------------     -------
        limited_dop_application     limit_dop               4
        ```

    1. Repeat the above steps, but don't enter anything in the box on the **Additional Connection Parameters** tab. The output changes, showing the default SSMS application name and the `default` workload group with the default `0` value for maximum DOP.

        ```output
        application_name                                    workload_group_name     max_dop
        ----------------                                    -------------------     -------
        Microsoft SQL Server Management Studio - Query      default                 0
        ```

1. To revert to the initial configuration of this example, disconnect all sessions using the `limit_dop` workload group, and execute the following T-SQL script. The script includes the following steps:
   1. Disable resource governor so that the classifier function can be dropped.
   1. Drop the workload group. This requires that no sessions are using this workload group.
   1. Reconfigure resource governor to reload the effective configuration without the classifier function and the workload group. This enables resource governor.
   1. Disable resource governor to revert to the initial configuration.
   
    ```sql
    /* Disable resource governor so that the classifier function can be dropped. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = NULL);
    DROP FUNCTION IF EXISTS dbo.rg_classifier;

    /* Drop the workload group. This requires that no sessions are using this workload group. */
    DROP WORKLOAD GROUP limit_dop;

    /* Reconfigure resource governor to reload the effective configuration without the classifier function and the workload group. This enables resource governor. */
    ALTER RESOURCE GOVERNOR RECONFIGURE;

    /* Disable resource governor to revert to the initial configuration. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ```
