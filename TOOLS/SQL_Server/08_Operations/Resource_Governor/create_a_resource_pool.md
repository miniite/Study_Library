---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/create_a_resource_pool"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a resource pool

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-resource-pool)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a resource pool using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/create-a-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can create a resource pool by using SQL Server Management Studio or Transact-SQL. To understand the concepts related to resource pools, see [Resource governor resource pool](<resource_governor_resource_pool/_index.md>).

<a id="BeforeYouBegin"></a>

<a id="LimitationsRestrictions"></a>

## Limitations

- The maximum CPU percentage must be equal to or higher than the minimum CPU percentage. The maximum memory percentage must be equal to or higher than the minimum memory percentage.
- The sums of the minimum CPU percentages and minimum memory percentages for all resource pools must not exceed 100.

<a id="Permissions"></a>

### Permissions

Creating a resource pool requires `CONTROL SERVER` permission.

<a id="CreRPProp"></a>

## Create a resource pool using SQL Server Management Studio

To create a resource pool using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to and including **Resource Governor**.
1. Open the **Resource Governor** context menu and select **Properties**.
1. In the **Resource pools** grid, select the empty row. This row labeled with an asterisk (`*`).
1. Select the empty cell in the **Name** column. Enter the resource pool name.
1. Select any other cells in the row you want to change, and enter new values.
1. To save the changes, select **OK**.

<a id="CreRPTSQL"></a>

## Create a resource pool using Transact-SQL

To create a resource pool using Transact-SQL:

1. Execute the [CREATE RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql) or [CREATE EXTERNAL RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql) statement specifying the property values to be set.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.

### Example

The following example creates a resource pool named `poolAdhoc` and makes the new configuration effective.

```sql
CREATE RESOURCE POOL poolAdhoc WITH (MAX_CPU_PERCENT = 20);

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

Resource pools can govern a variety of system resources. For more information, see [CREATE RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql).

For more samples and a complete walkthrough, see [Tutorial: Resource governor configuration examples and best practices](<resource_governor_walkthrough/_index.md>).

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Change resource pool settings](<change_resource_pool_settings.md>)
- [Delete a resource pool](<delete_a_resource_pool.md>)
- [Configure resource governor using a template](<configure_resource_governor_using_a_template.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [CREATE RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
- [CREATE EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql)
- [ALTER EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-resource-pool-transact-sql)
