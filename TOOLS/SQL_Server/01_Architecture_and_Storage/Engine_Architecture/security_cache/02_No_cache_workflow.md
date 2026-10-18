---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache/02_No_cache_workflow"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts - No cache workflow

[← Purpose](<01_Purpose.md>) · [Security cache definition →](<03_Security_cache_definition.md>) · section 2/5 of [Security cache concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the security cache is invalid, SQL Server follows a no cache workflow to validate permissions. This section describes the no cache workflow.

To demonstrate, consider the following query:

```sql
SELECT t1.Column1,
       t2.Column1
FROM Schema1.Table1 AS t1
     INNER JOIN Schema2.Table2 AS t2
         ON t1.Column1 = t2.Column2;
```

When the security cache is invalid, the service completes the steps described in the following workflow before it resolves the query.

![Diagram represents the no cache workflow.](<../../../_media/no_cache_workflow_8db43e.svg>)

For SQL Server the tasks without a security cache include:

1. Connect to the instance.
1. Perform login validation.
1. Create the security context token and login token. Details of these tokens are explained in the next section.
1. Connect to the database.
1. Create a database user token inside the database.
1. Check the membership of database roles. For example, db_datareader, db_datawriter, or db_owner.
1. Verify user permissions on all columns, for example, the permissions of the user on `t1.Column1` and `t2.Column1`.
1. Checks user permissions on all tables, such as `table1` and `table2`, and schema permissions on `Schema1` and `Schema2`.
1. Verifies database permissions.

SQL Server repeats the process for every single role that the user belongs to. Once all permissions are obtained, the server performs a check to ensure that the user has all the necessary grants in the chain and not a single deny in the chain. After the permission check is complete, the query execution begins.

For more information, review [Summary of the permission check algorithm](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-database-engine#summary-of-the-permission-check-algorithm).

To simplify validation, SQL Server uses a security cache.
