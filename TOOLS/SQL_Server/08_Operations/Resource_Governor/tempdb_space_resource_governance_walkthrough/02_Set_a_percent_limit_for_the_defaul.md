---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance_walkthrough/02_Set_a_percent_limit_for_the_defaul"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Examples to configure tempdb space resource governance - Set a percent limit for the `default` workload group

[← Set a fixed limit for the `default` workload group](<01_Set_a_fixed_limit_for_the_default.md>) · [Set a fixed limit for a user-defined workload group →](<03_Set_a_fixed_limit_for_a_user_defin.md>) · section 2/4 of [Tutorial: Examples to configure tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use examples to learn how to configure tempdb space resource governance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example configures `tempdb` data files so that the percent limit can be used, and then limits the total `tempdb` space consumption by the requests (queries) in the `default` workload group to a percent limit.

1. Set `FILEGROWTH` and `MAXSIZE` for all `tempdb` data files to meet the [requirements](<../tempdb_space_resource_governance/01_Get_started_with_resource_governor.md#percent-limit-configuration>), limiting the maximum size of `tempdb` to 1 GB.

    This example assumes that `tempdb` has four data files. You might need to adjust the script if your `tempdb` configuration uses a different number of files, or if the file logical names are different. You might also need to restart your SQL Server instance or reduce `tempdb` usage if you get error 5040, *MODIFY FILE failed for database 'tempdb' ... Size of file ... is greater than MAXSIZE ...* when running this script.

    ```sql
    ALTER DATABASE tempdb MODIFY FILE (NAME = N'tempdev', FILEGROWTH = 64 MB, MAXSIZE = 256 MB);
    ALTER DATABASE tempdb MODIFY FILE (NAME = N'temp2', FILEGROWTH = 64 MB, MAXSIZE = 256 MB);
    ALTER DATABASE tempdb MODIFY FILE (NAME = N'temp3', FILEGROWTH = 64 MB, MAXSIZE = 256 MB);
    ALTER DATABASE tempdb MODIFY FILE (NAME = N'temp4', FILEGROWTH = 64 MB, MAXSIZE = 256 MB);
    ```

1. Modify the `default` workload group to configure a five percent limit on the `tempdb` space consumption. With the 1-GB maximum `tempdb` size, this limits the `default` group to about 51 MB of `tempdb` space.

    ```sql
    ALTER WORKLOAD GROUP [default]
    WITH (GROUP_MAX_TEMPDB_DATA_PERCENT = 5);
    ```

1. If a fixed limit is set, remove it so it doesn't override the percent limit.

    ```sql
    ALTER WORKLOAD GROUP [default]
    WITH (GROUP_MAX_TEMPDB_DATA_MB = NULL);
    ```

1. Enable resource governor to make the configuration effective.

    ```sql
    ALTER RESOURCE GOVERNOR RECONFIGURE;
    ```

1. View the limits on `tempdb` space consumption.

    ```sql
    SELECT group_id,
           name,
           group_max_tempdb_data_mb,
           group_max_tempdb_data_percent
    FROM sys.resource_governor_workload_groups
    WHERE name = 'default';
    ```

1. Add data in `tempdb` to reach the limit.

    ```sql
    SELECT *
    INTO #m
    FROM sys.messages;
    ```

    The statement is aborted with error 1138.

1. Check the workload group statistics for `tempdb`.

    ```sql
    SELECT group_id,
           name,
           tempdb_data_space_kb,
           peak_tempdb_data_space_kb,
           total_tempdb_data_limit_violation_count
    FROM sys.dm_resource_governor_workload_groups
    WHERE name = 'default';
    ```

    The value in the `total_tempdb_data_limit_violation_count` column is incremented by 1, showing that one request in the `default` workload group was aborted because its `tempdb` space consumption was limited by resource governor.

1. Optionally, remove the limits for the `default` group and disable resource governor to revert to nongoverned space consumption in `tempdb`:

    ```sql
    ALTER WORKLOAD GROUP [default]
    WITH (GROUP_MAX_TEMPDB_DATA_MB = NULL, GROUP_MAX_TEMPDB_DATA_PERCENT = NULL);

    ALTER RESOURCE GOVERNOR DISABLE;
    ```

1. Optionally, revert the `tempdb` data file configuration changes made earlier in this example.
