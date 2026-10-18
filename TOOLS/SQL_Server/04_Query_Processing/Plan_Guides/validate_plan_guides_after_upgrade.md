---
id: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides/validate_plan_guides_after_upgrade"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/validate-plan-guides-after-upgrade"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Validate plan guides after upgrade

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/validate-plan-guides-after-upgrade)

<!-- explainer:start -->
> **From Microsoft Learn** - When you upgrade your application to a new release of SQL Server, we recommend that you re-evaluate and test plan guide definitions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/validate-plan-guides-after-upgrade](https://learn.microsoft.com/en-us/sql/relational-databases/performance/validate-plan-guides-after-upgrade); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

> **Important**
> [Query Store hints](<../Query_Store/query_store_hints/_index.md>) provide an easier-to-use method for shaping query plans without changing application code. Query Store hints are simpler than plan guides. Query Store hints are available in Azure SQL Database, SQL database in Microsoft Fabric, Azure SQL Managed Instance, and in SQL Server 2022 (16.x) and later versions.

We recommend re-evaluating and testing plan guide definitions when you upgrade your application to a new release of SQL Server. Performance tuning requirements and plan guide matching behavior may change. Although an invalid plan guide will not cause a query to fail, the plan is compiled without using the plan guide and may not be the best choice. After upgrading a database to a newer version of the Database Engine, we recommend that you perform the following tasks:
  
- Validate existing plan guides by using the [sys.fn_validate_plan_guide](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-validate-plan-guide-transact-sql) function.  
  
- Use extended events to monitor for misguided plans for some period of time by using the [Plan Guide Unsuccessful](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/plan-guide-unsuccessful-event-class) event.
