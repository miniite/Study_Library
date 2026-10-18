---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance_walkthrough/03_Set_a_fixed_limit_for_a_user_defin"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Examples to configure tempdb space resource governance - Set a fixed limit for a user-defined workload group

[← Set a percent limit for the `default` workload group](<02_Set_a_percent_limit_for_the_defaul.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Tutorial: Examples to configure tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use examples to learn how to configure tempdb space resource governance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example creates a new workload group, and then creates a classifier function to assign sessions with a specific application name to this workload group.

For the purposes of this example, the fixed limit on the `tempdb` space consumption for the workload group is set to a small value of 1 MB. The example then shows that an attempt to allocate space in `tempdb` that exceeds the limit is aborted.

1. Create a workload group and limit its `tempdb` space consumption to 1 MB.

    ```sql
    CREATE WORKLOAD GROUP limited_tempdb_space_group
    WITH (GROUP_MAX_TEMPDB_DATA_MB = 1);
    ```

1. Create the classifier function in the `master` database. The classifier uses the built-in [APP_NAME](https://learn.microsoft.com/en-us/sql/t-sql/functions/app-name-transact-sql) function to determine the application name specified in the client connection string. If the application name is set to `limited_tempdb_application`, the function returns `limited_tempdb_space_group` as the name of the workload group to use. Otherwise, the function returns `default` as the workload group name.

    ```sql
    USE master;
    GO

    CREATE FUNCTION dbo.rg_classifier()
    RETURNS sysname
    WITH SCHEMABINDING
    AS
    BEGIN

    DECLARE @WorkloadGroupName sysname = N'default';

    IF APP_NAME() = N'limited_tempdb_application'
        SELECT @WorkloadGroupName = N'limited_tempdb_space_group';

    RETURN @WorkloadGroupName;

    END;
    GO
    ```

1. Modify resource governor to use the classifier function, and reconfigure resource governor to use the new configuration.

    ```sql
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = dbo.rg_classifier);
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ```

1. Open a new session that is classified into the `limited_tempdb_space_group` workload group.

    1. In SQL Server Management Studio (SSMS), select **File** on the main menu, **New**, **Database Engine Query**.
    1. In the **Connect to Database Engine** dialog, specify the same Database Engine instance where you created the workload group and the classifier function in the previous steps.

       Select the **Additional Connection Parameters** tab, and enter `App=limited_tempdb_application`. This makes SSMS use `limited_tempdb_application` as the application name when connecting to the instance. The `APP_NAME()` function in the classifier returns this value as well.

    1. Select **Connect** to open a new session.

1. Execute the following statement in the query window opened in the previous step. The output should show that your session is classified into the `limited_tempdb_space_group` workload group.

    ```sql
    SELECT wg.name AS workload_group_name
    FROM sys.dm_exec_sessions AS s
    INNER JOIN sys.dm_resource_governor_workload_groups AS wg
    ON s.group_id = wg.group_id
    WHERE s.session_id = @@SPID;
    ```

1. Execute the following statement in the same query window.

    ```sql
    SELECT REPLICATE('S', 100) AS c
    INTO #t1;
    ```

    The statement completes successfully. Execute the following statement in the same query window:

    ```sql
    SELECT REPLICATE(CAST ('F' AS NVARCHAR (MAX)), 1000000) AS c
    INTO #t2;
    ```

    The statement is aborted with error 1138 because it attempts to exceed the 1-MB `tempdb` space consumption limit for the workload group.

1. See the current and peak `tempdb` space consumption by the `limited_tempdb_space_group` workload group.

    ```sql
    SELECT group_id,
           name,
           tempdb_data_space_kb,
           peak_tempdb_data_space_kb,
           total_tempdb_data_limit_violation_count
    FROM sys.dm_resource_governor_workload_groups
    WHERE name = 'limited_tempdb_space_group';
    ```

    The value in the `total_tempdb_data_limit_violation_count` column is 1, showing that one request in this workload group was aborted because its `tempdb` space consumption was limited by resource governor.

1. Optionally, to revert to the initial configuration of this example, disconnect all sessions using the `limited_tempdb_space_group` workload group, and execute the following T-SQL script:

    ```sql
    /* Disable resource governor so that the classifier function can be dropped. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = NULL);
    DROP FUNCTION IF EXISTS dbo.rg_classifier;

    /* Drop the workload group. This requires that no sessions are using this workload group. */
    DROP WORKLOAD GROUP limited_tempdb_space_group;

    /* Reconfigure resource governor to reload the effective configuration without the classifier function and the workload group. This enables resource governor. */
    ALTER RESOURCE GOVERNOR RECONFIGURE;

    /* Disable resource governor to revert to the initial configuration. */
    ALTER RESOURCE GOVERNOR DISABLE;
    ```

    Because SSMS retains connection parameters in the **Additional Connection Parameters** tab, make sure to remove the `App` parameter the next time you connect to the same Database Engine instance. This avoids your connections getting classified into the `limited_tempdb_space_group` workload group if it exists.
