---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/delete_a_workload_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-workload-group"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete a workload group

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-workload-group)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to delete a workload group using either SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-workload-group](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/delete-a-workload-group); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can delete a workload group or resource pool using either SQL Server Management Studio or Transact-SQL.

<a id="LimitationsRestrictions"></a>

### Limitations

You can't delete a workload group if it contains active sessions.

If a workload group contains active sessions, deleting the workload group fails when the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement is executed to apply the change. To avoid this problem, you can take one of the following actions:

- Wait until all sessions in the affected group disconnect, and then execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.
- Explicitly stop sessions in the affected group by using the [KILL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/kill-transact-sql) command, and then execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement. If you decide that you don't want to explicitly stop sessions, re-create the group by using the original name and settings.
- Restart the server. When the server restarts, the deleted group is deleted permanently.

<a id="Permissions"></a>

### Permissions

Deleting a workload group requires the `CONTROL SERVER` permission.

<a id="DelWGObjEx"></a>

## Delete a workload group using Object Explorer in SQL Server Management Studio

To delete a workload group using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to and including **Resource Pools**.
1. Expand **Resource Pools** down to and including the **Workload Groups** node in the resource pool that contains the workload group to be deleted.
1. Open the context menu for the workload group and select **Delete**.
1. In the **Delete Object** window, the workload group is listed in the **Object to be deleted** list. To delete the workload group, select **OK**.

<a id="DelWGRGProp"></a>

## Delete a workload group using resource governor properties

To delete a workload group by using the resource governor properties page:

1. In Object Explorer, expand the **Management** node down to and including **Resource Pools**.
1. Open the context menu for the resource pool that contains the workload group to be deleted and select **Properties**. This opens the **Resource Governor Properties** page.
1. In the **Workload groups for resource pool** window, select the row for the workload group to be deleted. Open the context menu and select **Delete**.
1. To delete the workload group, select **OK**.

<a id="DelWGTSQL"></a>

## Delete a workload group using Transact-SQL

To delete a workload group using Transact-SQL:

1. Execute the [DROP WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-workload-group-transact-sql) statement specifying the name of the workload group to delete.
1. Before you execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement, verify that there are no active requests in the workload group being deleted. If there are active requests, `ALTER RESOURCE GOVERNOR` fails. For more information and for solutions, see [Limitations and restrictions](#LimitationsRestrictions).
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.

### Example

The following example deletes a workload group named `groupAdhoc` and makes the new configuration effective.

```sql
DROP WORKLOAD GROUP groupAdhoc;

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Create a workload group](<create_a_workload_group.md>)
- [Delete a resource pool](<delete_a_resource_pool.md>)
- [DROP WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-workload-group-transact-sql)
- [DROP RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-resource-pool-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
