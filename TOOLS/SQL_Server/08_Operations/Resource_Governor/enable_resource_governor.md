---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/enable_resource_governor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/enable-resource-governor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable resource governor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/enable-resource-governor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable resource governor using either SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/enable-resource-governor](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/enable-resource-governor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Resource governor is turned off by default. You can enable resource governor using either SQL Server Management Studio or Transact-SQL.

For configuration and monitoring examples and to learn resource governor best practices, see [Tutorial: Resource governor configuration examples and best practices](<resource_governor_walkthrough/_index.md>).

Enabling resource governor has the following results:

- The classifier function is executed for new connections so that workloads can be assigned to workload groups.
- The resource limits that are specified in resource governor configuration are honored and enforced.

<a id="LimitationsRestrictions"></a>

### Limitations

You can't use the `ALTER RESOURCE GOVERNOR` statement as part of a user transaction.

<a id="Permissions"></a>

### Permissions

Enabling resource governor requires the `CONTROL SERVER` permission.

<a id="RGOnObjEx"></a>

## Enable resource governor using Object Explorer in SQL Server Management Studio

To enable resource governor using Object Explorer in [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to **Resource Governor**.
1. From the **Resource Governor** context menu, select **Enable**.

<a id="RGOnProp"></a>

## Enable resource governor using resource governor properties

To enable resource governor by using the resource governor properties page:

1. In SQL Server Management Studio, open Object Explorer and expand the **Management** node down to **Resource Governor**.
1. From the **Resource Governor** context menu, select **Properties**.
1. Select the **Enable Resource Governor** check box and select **OK**.

<a id="RGOnTSQL"></a>

## Enable resource governor using Transact-SQL

To enable resource governor using Transact-SQL, execute the `ALTER RESOURCE GOVERNOR RECONFIGURE` statement.

### Example

The following example enables resource governor and makes all prior resource governor configuration changes effective.

```sql
ALTER RESOURCE GOVERNOR RECONFIGURE;
```

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
