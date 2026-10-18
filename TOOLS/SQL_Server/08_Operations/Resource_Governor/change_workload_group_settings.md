---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/change_workload_group_settings"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-workload-group-settings"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change workload group settings

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-workload-group-settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to change workload group settings of the default and user-defined workload groups using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-workload-group-settings](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-workload-group-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can change workload group settings by using SQL Server Management Studio or Transact-SQL.

<a id="Permissions"></a>

## Permissions

Changing workload group settings requires the `CONTROL SERVER` permission.

<a id="ChgWGProp"></a>

## Change workload group settings using SQL Server Management Studio

To change workload group settings using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In Object Explorer, expand the **Management** node down to and including the **Workload Groups** folder that contains the workload group to be modified.
1. Use the context menu for the workload group to be modified, and select **Properties**.
1. In the **Resource Governor Properties** page, select the row for the workload group in the **Workload groups for resource pool** grid.
1. Select the cells in the row to be changed, and enter new values.
1. To save the changes, select **OK**.

<a id="ChgWGTSQL"></a>

## Change workload group settings using Transact-SQL

To change workload group settings using Transact-SQL:

1. Execute the [ALTER WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql) statement specifying the values to be changed.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement for the changes to take effect.

### Example

The following example changes the max memory grant percent setting for the workload group named `groupAdhoc` and makes the new configuration effective.

```sql
ALTER WORKLOAD GROUP groupAdhoc WITH (REQUEST_MAX_MEMORY_GRANT_PERCENT = 30);

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Create a workload group](<create_a_workload_group.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Change resource pool settings](<change_resource_pool_settings.md>)
- [ALTER WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql)
- [ALTER RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-pool-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
