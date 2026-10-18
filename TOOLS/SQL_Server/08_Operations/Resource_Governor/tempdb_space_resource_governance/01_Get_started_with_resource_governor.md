---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance/01_Get_started_with_resource_governor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tempdb space resource governance - Get started with resource governor + Set limits on tempdb space consumption

[← overview](<_index.md>) · [How it works →](<02_How_it_works.md>) · section 1/5 of [Tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use Resource Governor to prevent runaway workloads from consuming a large amount of space in tempdb.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Get started with resource governor

Resource governor provides a flexible framework to set different `tempdb` space limits for different applications, users, user groups, etc. You can set limits based on custom logic as well.

If you're new to resource governor in SQL Server, see [resource governor](<../resource_governor/_index.md>) to learn about its concepts and capabilities.

For a resource governor configuration walkthrough and best practices, see [Tutorial: Resource governor configuration examples and best practices](<../resource_governor_walkthrough/_index.md>).

You can limit `tempdb` space consumption by a workload group in one of two ways:

- Set a **fixed limit** by using the `GROUP_MAX_TEMPDB_DATA_MB` argument.

    Use the fixed limit when you know the workload `tempdb` usage requirements in advance or when the `tempdb` size doesn't change.
- Set a **percent limit** by using the `GROUP_MAX_TEMPDB_DATA_PERCENT` argument.

    Use the percent limit when you might change the maximum size of `tempdb` over time and you want the `tempdb` space available to each workload group to change proportionally without changing workload group configuration. For example, if you scale up an Azure VM running SQL Server and increase the maximum `tempdb` size, the `tempdb` space available to each workload group with a percent limit increases as well.

For more information about the `GROUP_MAX_TEMPDB_DATA_MB` and `GROUP_MAX_TEMPDB_DATA_PERCENT` arguments, see [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql#group_max_tempdb_data_mb--value) or [ALTER WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql#group_max_tempdb_data_mb--value).

If you specify both fixed and percent limits for the same workload group, the fixed limit takes precedence over the percent limit.

On a given SQL Server instance, you can have a mix of workload groups with fixed limits, percent limits, or no limits on `tempdb` space consumption. To view effective limits, see the [View effective tempdb space limits per workload group](#view-effective-tempdb-space-limits-per-workload-group) example.

### Percent limit configuration

When you run the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement, percent limits take effect according to the following table:

| Configuration | Description | Tempdb maximum size (100%) | Percent limit in effect |
| --- | --- | --- | --- |
| - `GROUP_MAX_TEMPDB_DATA_MB` isn't set<br />- For all data files, `MAXSIZE` isn't `UNLIMITED`<br />- For all data files, `FILEGROWTH` isn't zero | `tempdb` data files can autogrow up to their maximum size | The sum of `MAXSIZE` values for all data files | Yes |
| - `GROUP_MAX_TEMPDB_DATA_MB` isn't set<br />- For all data files, `MAXSIZE` is `UNLIMITED`<br />- For all data files, `FILEGROWTH` is zero | `tempdb` data files are pregrown to their intended sizes and can't grow further | The sum of `SIZE` values for all data files | Yes |
| All other configurations | | | No |

To view your `tempdb` configuration, see the [View tempdb data file configuration](#view-tempdb-data-file-configuration) example.

When using percent limits, consider the following:

- If you set `GROUP_MAX_TEMPDB_DATA_PERCENT` and execute the [ALTER RESOURCE GOVERNOR RECONFIGURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql) statement, but the data file configuration doesn't meet the requirements, the statement completes successfully and the percent limits are stored, but they aren't enforced. In this case, you receive warning message 10989, severity 10, which is also logged in the error log:

  ```output
  GROUP_MAX_TEMPDB_DATA_PERCENT is not in effect because tempdb
  configuration requirements aren't met.
  ```

- To make the percent limits effective, reconfigure `tempdb` data files to meet the requirements and execute `ALTER RESOURCE GOVERNOR RECONFIGURE` again. For more information about configuring `SIZE`, `FILEGROWTH`, and `MAXSIZE`, see [ALTER DATABASE File and Filegroup Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options).
- If a percent limit is in effect, and you add, remove, or resize `tempdb` data files, you must execute `ALTER RESOURCE GOVERNOR RECONFIGURE` to update resource governor with the new maximum size of `tempdb` (100%).

> **Note**
> For a new SQL Server instance, data file `MAXSIZE` is `UNLIMITED` and `FILEGROWTH` is greater than zero, which means that percent limits aren't effective. To use percent limits, you must either:
> - Pregrow `tempdb` data files to their intended sizes and set `FILEGROWTH` to zero.
> - Set the `MAXSIZE` of each data file to a limited value.
> - For each `tempdb` data file volume, make sure that the sum of `MAXSIZE` values for files on the volume is less than or equal to the available disk space on the volume. For example, if a volume has 100 GB of free space and has two `tempdb` data files, make the `MAXSIZE` of each file 50 GB or less.
