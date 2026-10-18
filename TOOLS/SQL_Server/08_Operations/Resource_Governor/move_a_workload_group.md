---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/move_a_workload_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/move-a-workload-group"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move a workload group

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/move-a-workload-group)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to move a resource governor workload group to a different resource pool by using either SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/move-a-workload-group](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/move-a-workload-group); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can move a resource governor workload group to a different resource pool by using either SQL Server Management Studio or Transact-SQL.

You can't move a workload group if there's a pending resource governor configuration operation.

<a id="LimitationsRestrictions"></a>

### Limitations

- You can't move a workload group if there's a pending resource governor configuration operation. You can determine whether there's a configuration pending by querying the [sys.dm_resource_governor_configuration](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-resource-governor-configuration-transact-sql) dynamic management view to get the current value of the `is_configuration_pending` column.
- If a workload group contains active sessions, moving it to a different resource pool fails when the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement is executed to apply the change. To avoid this problem, you can take one of the following actions:
  - Wait until all sessions in the affected group disconnect, and then execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.
  - Explicitly stop sessions in the affected group by using the [KILL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/kill-transact-sql) T-SQL command, and then execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement. If you decide that you don't want to explicitly stop sessions, move the group to the original resource pool.
  - Restart the server. When the server restarts, a moved group uses the new resource pool assignment.

<a id="Permissions"></a>

### Permissions

Moving a workload group requires the `CONTROL SERVER` permission.

<a id="MoveWGSSMS"></a>

## Move a workload group using SQL Server Management Studio

To move a workload group by using [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In Object Explorer, expand the **Management** node down to **Resource Governor**.
1. Open the **Resource Governor** context menu and select **Properties**. This opens the **Resource Governor Properties** page.
1. In the **Resource Pools** grid, select the resource pool containing the workload group to be moved. The **Workload Groups** grid now lists the workload groups in that resource pool.
1. In the **Workload Groups** grid, open the context menu for the workload group to be moved, and select **Move to**. This opens a **Move Workload Group** window.
1. Available resource pools are displayed in the window. Select the resource pool that you want to move the workload group to, and select **OK**.
1. Select **OK** to execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.
1. If the create or reconfigure operation fails for the resource pool or workload group, a summary error message appears below the title of the property page. To see a detailed error message, select the down arrow on the error message.

<a id="MoveWGTSQL"></a>

## Move a workload group using Transact-SQL

To move a workload group by using Transact-SQL:

1. Execute the [ALTER WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql) statement specifying the name of the workload group to be moved and the resource pool to which it should be moved.
1. Execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.

### Example

The following example moves a workload group named `groupAdhoc` to the `default` resource pool.

```sql
ALTER WORKLOAD GROUP groupAdhoc USING [default];

ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Create a resource pool](<create_a_resource_pool.md>)
- [Create a workload group](<create_a_workload_group.md>)
- [ALTER WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
