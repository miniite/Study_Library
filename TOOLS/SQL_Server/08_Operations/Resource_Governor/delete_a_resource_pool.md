---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/delete_a_resource_pool"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete a resource pool

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-resource-pool)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to delete a resource pool using either SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can delete a resource pool by using either SQL Server Management Studio or Transact-SQL.

<a id="BeforeYouBegin"></a>
<a id="LimitationsRestrictions"></a>

## Limitations

- You can't delete the built-in `default` or `internal` resource pools.
- You can't delete a resource pool if it contains workload groups. For more information, see [Delete a workload group](<delete_a_workload_group.md>).

<a id="Permissions"></a>

## Permissions

Deleting a resource pool requires `CONTROL SERVER` permission.

<a id="DelRPSSMS"></a>

## Delete a resource pool using Object Explorer

To delete a resource pool using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to and including **Resource Governor**.
1. Open the context menu of the resource pool to be deleted and select **Delete**.
1. In the **Delete Object** window, the resource pool is listed in the **Object to be deleted** list. To delete the resource pool, select **OK**.

    > **Note**
    >  If the resource pool that you are trying to delete contains a workload group, this action fails.

<a id="DelRPTSQL"></a>

## Delete a resource pool using Transact-SQL

To delete a resource pool using Transact-SQL:

1. Execute the [DROP RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-resource-pool-transact-sql) or [DROP EXTERNAL RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-external-resource-pool-transact-sql) statement specifying the name of the resource pool to delete.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement for the changes to take effect.

### Example

The following example deletes a resource pool named `poolAdhoc` and makes the new configuration effective.

```sql
DROP RESOURCE POOL poolAdhoc;

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Change resource pool settings](<change_resource_pool_settings.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [DROP WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-workload-group-transact-sql)
- [DROP RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-resource-pool-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
- [DROP EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-external-resource-pool-transact-sql)
- [CREATE EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql)
- [ALTER EXTERNAL RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-resource-pool-transact-sql)
