---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/configure_resource_governor_using_a_template"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/configure-resource-governor-using-a-template"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure resource governor using a template

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/configure-resource-governor-using-a-template)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure resource governor by using a template that is provided in SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/configure-resource-governor-using-a-template](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/configure-resource-governor-using-a-template); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can configure resource governor using a template that is provided in SQL Server Management Studio.

<a id="BeforeYouBegin"></a>

Use the following steps to open and modify a template that creates a resource pool and a workload group for the pool. In addition, this template enables you to create a classifier function that assigns new connections to either the default group or the workload group that you create.

<a id="Permissions"></a>

## Permissions

The resource governor Transact-SQL statements in the template require the `CONTROL SERVER` permission.

<a id="ConfRGTemplate"></a>

## Configure resource governor using a template

To configure resource governor using a template in [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms):

1. In SQL Server Management Studio, open the **View** menu and select **Template Explorer**.
1. In **Template Explorer**, expand **Resource governor**, and then select **Configure Resource governor**.
1. In **Connect to Database Engine**, enter the required information, and then select **OK**. the template `Configure Resource governor.sql` opens in the query editor. Use this template to create and configure a resource pool, a workload group, and a classifier function.
1. To change the values in the template, use the `Control+Shift+M` key combination. In the **Specify Values for Template Parameters** window, enter the values that you want to use.
1. To populate the template with the values you entered, select **OK**.
1. To execute the query, select **Execute**.

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Resource governor workload group](<resource_governor_workload_group.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [View and modify resource governor properties](<view_resource_governor_properties.md>)
- [CREATE RESOURCE POOL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql)
- [CREATE WORKLOAD GROUP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql)
- [CREATE FUNCTION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql)
- [ALTER RESOURCE GOVERNOR (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql)
