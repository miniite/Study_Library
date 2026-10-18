---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_classifier_function/02_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor classifier function - Examples

[← Classification](<01_Classification.md>) · [overview ↑](<_index.md>) · section 2/2 of [Resource governor classifier function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - The resource governor classification process uses the classifier function to assign incoming sessions to a workload group based on session attributes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The resource governor classifier function can use a wide variety of custom logic. For more examples and a walkthrough, see [Tutorial: Resource governor configuration examples and best practices](<../resource_governor_walkthrough/_index.md>).

#### A. Host name

This function classifies sessions from a specific hostname into a workload group named `Reports`, using the [HOST_NAME()](https://learn.microsoft.com/en-us/sql/t-sql/functions/host-name-transact-sql) built-in system function. All other sessions continue to be classified into the `default` workload group.

```sql
CREATE FUNCTION dbo.rg_classifier()
RETURNS sysname
WITH SCHEMABINDING
AS
BEGIN
    DECLARE @grp_name sysname = 'default';

    IF (HOST_NAME() IN ('reportserver1','reportserver2'))
        SET @grp_name = 'Reports';
    
    RETURN @grp_name;
END;
GO
```

#### B. User name

This function classifies sessions from specific user names or service account names into a workload group named `Reports`, using the [SUSER_SNAME()](https://learn.microsoft.com/en-us/sql/t-sql/functions/suser-sname-transact-sql) built-in system function. All other sessions continue to be classified into the `default` workload group.

```sql
CREATE FUNCTION dbo.rg_classifier()
RETURNS sysname
WITH SCHEMABINDING
AS
BEGIN
    DECLARE @grp_name sysname = 'default';

    IF (SUSER_SNAME() IN ('Reporting', 'domain/svc_reporting'))
        SET @grp_name = 'Reports';
    
    RETURN @grp_name;
END;
GO
```

#### C. Application name

This function classifies sessions from specific application names into a workload group named `Adhoc`, using the [APP_NAME()](https://learn.microsoft.com/en-us/sql/t-sql/functions/app-name-transact-sql) built-in system function. All other sessions continue to be classified into the `default` workload group.

> **Important**
> An application or user can provide any application name as part of the connection string. Users can connect via a wide variety of applications.

```sql
CREATE FUNCTION dbo.rg_classifier()
RETURNS sysname
WITH SCHEMABINDING
AS
BEGIN
    DECLARE @grp_name sysname = 'default';

    IF (APP_NAME() IN ('Microsoft SQL Server Management Studio - Query','azdata'))
        SET @grp_name = 'Adhoc';
    
    RETURN @grp_name;
END;
GO
```

## Related content

- [Resource governor](<../resource_governor/_index.md>)
- [Enable resource governor](<../enable_resource_governor.md>)
- [Resource governor resource pool](<../resource_governor_resource_pool/_index.md>)
- [Resource governor workload group](<../resource_governor_workload_group.md>)
- [Configure resource governor using a template](<../configure_resource_governor_using_a_template.md>)
- [View and modify resource governor properties](<../view_resource_governor_properties.md>)
