---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance_walkthrough/01_Set_a_fixed_limit_for_the_default"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Examples to configure tempdb space resource governance - Set a fixed limit for the `default` workload group

[← overview](<_index.md>) · [Set a percent limit for the `default` workload group →](<02_Set_a_percent_limit_for_the_defaul.md>) · section 1/4 of [Tutorial: Examples to configure tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use examples to learn how to configure tempdb space resource governance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example limits the total `tempdb` space consumption by the requests (queries) in the `default` workload group to a fixed limit.

1. Modify the `default` workload group to configure a fixed 20-GB limit on `tempdb` space consumption.

    ```sql
    ALTER WORKLOAD GROUP [default]
    WITH (GROUP_MAX_TEMPDB_DATA_MB = 20480);
    ```

1. Enable resource governor to make the current configuration effective.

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

1. Check the current `tempdb` space consumption by the `default` workload group, add data in `tempdb` by creating a temporary table and inserting one row, and then check the space consumption again to see the increase.

    ```sql
    SELECT group_id,
           name,
           tempdb_data_space_kb
    FROM sys.dm_resource_governor_workload_groups
    WHERE name = 'default';

    SELECT REPLICATE('A', 1000) AS c
    INTO #t;

    SELECT group_id,
           name,
           tempdb_data_space_kb
    FROM sys.dm_resource_governor_workload_groups
    WHERE name = 'default';
    ```

1. Optionally, remove the limits for the `default` group and disable resource governor to revert to nongoverned space consumption in `tempdb`:

    ```sql
    ALTER WORKLOAD GROUP [default]
    WITH (GROUP_MAX_TEMPDB_DATA_MB = NULL, GROUP_MAX_TEMPDB_DATA_PERCENT = NULL);

    ALTER RESOURCE GOVERNOR DISABLE;
    ```
