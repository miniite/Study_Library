---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/create_a_workload_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-workload-group"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a workload group

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-workload-group)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a workload group using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-workload-group](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-workload-group); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can create a workload group by using SQL Server Management Studio or Transact-SQL.

<a id="Permissions"></a>

## Permissions

Creating a workload group requires the `CONTROL SERVER` permission.

<a id="CreRPProp"></a>

## Create a workload group using SQL Server Management Studio

To create a workload group using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In Object Explorer, expand the **Management** node down to and including the resource pool that contains the workload group to be modified.
1. Use the **Workload Groups** context menu, and select **New Workload Group**.
1. In the **Resource pools** grid, ensure the resource pool where you want to add the workload group is selected.
1. The **Workload groups for resource pool** grid has a new row with a blank name and default values in the other columns.
1. Select the **Name** cell and enter a name for the workload group.
1. Select any other cells in the row you want to change from their default settings, and enter new values.
1. To save the changes, select **OK**.

<a id="CreRPTSQL"></a>

## Create a workload group using Transact-SQL

To create a workload group by using Transact-SQL:

1. Execute the [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql) statement specifying the values to be set.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement for the changes to take effect.

### Example

The following example creates a workload group named `groupAdhoc` in the resource pool named `poolAdhoc`, and configures the maximum memory grant per request.

```sql
CREATE WORKLOAD GROUP groupAdhoc WITH (REQUEST_MAX_MEMORY_GRANT_PERCENT = 30)
USING poolAdhoc;

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

Resource pools can govern a variety of system resources. For more information, see [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql).

For more samples and a complete walkthrough, see [Tutorial: Resource governor configuration examples and best practices](<resource_governor_walkthrough/_index.md>).

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Change workload group settings](<change_workload_group_settings.md>)
- [Tutorial: Resource governor configuration examples and best practices](<resource_governor_walkthrough/_index.md>)
- [CREATE WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
- [CREATE EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql)
