---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache/04_Known_issues"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts - Known issues

[← Security cache definition](<03_Security_cache_definition.md>) · [Best practices →](<05_Best_practices.md>) · section 4/5 of [Security cache concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes issues with the security cache.

### Security cache invalidations

Various scenarios can trigger security cache invalidations at either the database or server level. When an invalidation occurs, all current cache entries are invalidated. All future queries and permission checks follow the full "No cache" workflow until the caches are repopulated. Invalidation can significantly affect server performance, especially under high load, as all active connections need to rebuild the cached entries. Repeated cache invalidations can make this impact worse. Invalidations in the `master` database are treated as server-wide invalidations, affecting the caches in all databases on the instance. 

SQL Server 2025 introduces a feature that invalidates caches for only a specific login. This means that when security cache entries are invalidated, only those entries belonging to the affected login are affected. For instance, if you grant login L1 a new permission, the tokens for login L2 remain unaffected.

As an initial step, this feature applies to the CREATE, ALTER and DROP login scenarios, and permission changes for individual logins. Group logins continue to experience server-level invalidation.

The table below lists all security Data Definition Language (DDL) actions that invalidate the security cache.

| Action | Subject | Scope |
| --- | --- | --- |
| `CREATE/ALTER/DROP` | `APPLICATION ROLE`<br />`SYMMETRIC KEY`<br />`ASYMMETRIC KEY`<br />`AUTHORIZATION`<br />`CERTIFICATE`<br />`ROLE`<br />`SCHEMA`<br />`USER` | Specified database |
| `DROP` | *Any* object that appears in [sys.all_objects](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-all-objects-transact-sql) or any securable listed in the database or schema-scoped [securable list](https://learn.microsoft.com/en-us/sql/relational-databases/security/securables). | Specified database |
| `GRANT/DENY/REVOKE` | *Any* [permission](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-database-engine) to securable contained by database or schema. | Specified database |
| `CREATE/ALTER/DROP` | `LOGIN`<br />(`SERVICE`) `MASTER KEY` | SQL Server instance |
| `ALTER` | `DATABASE` | Specified database |

### Query performance when the size of TokenAndPermUserStore grows

Performance issues, such as high CPU usage and increased memory consumption, can be caused by excessive entries in the TokenAndPermUserStore cache. By default, SQL Server only cleans up entries in this cache when it detects internal memory pressure. However, on servers with plenty of RAM, internal memory pressure might not occur frequently. As the cache grows, the time required to search for existing entries to reuse increases. This cache is managed by a spinlock, allowing only one thread to perform the search at a time. Consequently, this behavior can lead to decreased query performance and higher CPU usage.

#### Workaround

SQL Server provides two trace flags (TF) that can be used to set a quota for the TokenAndPermUserStore cache. By default, there's no quota, meaning the cache can hold an unlimited number of entries.

- TF 4618: Limits the number of entries in the TokenAndPermUserStore to 1024.
- TF 4618 and TF 4610: Limits the number of entries in the TokenAndPermUserStore to 8192. If the low entry count limit of TF 4618 causes other performance issues, it's recommended to use trace flags 4610 and 4618 together. For more information, see [Set trace flags with DBCC TRACEON](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql).

For more information, you can refer to the article [Performance issues can be caused by excessive entries in the TokenAndPermUserStore cache - SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/token-and-perm-user-store-perf-issue)
