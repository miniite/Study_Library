---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/disable_resource_governor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/disable-resource-governor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable resource governor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/disable-resource-governor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to disable resource governor using either SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/disable-resource-governor](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/disable-resource-governor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can disable resource governor using either SQL Server Management Studio or Transact-SQL.

Disabling resource governor has the following immediate effects:

- The classifier function isn't executed when a new connection is opened.
- New connections are automatically classified into the `default` workload group.
- All existing workload group and resource pool settings are reset to their default values.
- No events are fired when limits are reached.
- Resource governor configuration changes can be made, but the changes don't take effect until resource governor is enabled.

<a id="LimitationsRestrictions"></a>

### Limitations

You can't use the `ALTER RESOURCE GOVERNOR` statement as part of a user transaction.

<a id="Permissions"></a>

### Permissions

Disabling resource governor requires the `CONTROL SERVER` permission.

<a id="RGOffObjEx"></a>

## Disable resource governor using Object Explorer in SQL Server Management Studio

To disable resource governor using Object Explorer in [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to **Resource Governor**.
1. From the **Resource Governor** context menu, select **Disable**.

<a id="RGOffProp"></a>

## Disable resource governor using resource governor properties

To disable resource governor using the resource governor properties page:

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to **Resource Governor**.
1. From the **Resource Governor** context menu, select **Properties**.
1. Clear the **Enable Resource Governor** check box and select **OK**.

<a id="RGOffTSQL"></a>

## Disable resource governor using Transact-SQL

To disable resource governor using Transact-SQL, execute the `ALTER RESOURCE GOVERNOR DISABLE` statement.

### Example

 The following example disables resource governor.

```sql
ALTER RESOURCE GOVERNOR DISABLE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
