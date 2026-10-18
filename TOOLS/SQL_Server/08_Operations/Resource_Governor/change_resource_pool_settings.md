---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/change_resource_pool_settings"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-resource-pool-settings"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change resource pool settings

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-resource-pool-settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to change resource pool settings using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-resource-pool-settings](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/change-resource-pool-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can change resource pool settings by using SQL Server Management Studio or Transact-SQL.

<a id="BeforeYouBegin"></a>
<a id="LimitationsRestrictions"></a>

## Limitations

- The maximum CPU percentage must be equal to or higher than the minimum CPU percentage. The maximum memory percentage must be equal to or higher than the minimum memory percentage.
- The sums of the minimum CPU percentages and minimum memory percentages for all resource pools must not exceed 100.

<a id="Permissions"></a>

## Permissions

Changing resource pool settings requires the `CONTROL SERVER` permission.

<a id="ChgRPProp"></a>

## Change resource pool settings using SQL Server Management Studio

To change resource pool settings using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to and including **Resource Pools**.
1. Use the context menu for the resource pool to be modified, and select **Properties**.
1. In the **Resource Governor Properties** page, select the row for the resource pool in the **Resource pools** grid.
1. Select the cells in the row to be changed, and enter new values.
1. To save the changes, select **OK**

<a id="ChgRPTSQL"></a>

## Change resource pool settings using Transact-SQL

To change resource pool settings using Transact-SQL:

1. Execute the [ALTER RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-pool-transact-sql) or [ALTER EXTERNAL RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-resource-pool-transact-sql) statement specifying the values to be changed.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement for the changes to take effect.

### Example

The following example changes the max CPU percentage setting for the resource pool named `poolAdhoc` and makes the new configuration effective.

```sql
ALTER RESOURCE POOL poolAdhoc WITH (MAX_CPU_PERCENT = 25);

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Delete a resource pool](<delete_a_resource_pool.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [ALTER RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-pool-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
- [CREATE EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql)
- [ALTER EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-resource-pool-transact-sql)
