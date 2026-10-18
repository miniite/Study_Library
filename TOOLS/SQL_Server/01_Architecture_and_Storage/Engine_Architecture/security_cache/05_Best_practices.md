---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache/05_Best_practices"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts - Best practices

[← Known issues](<04_Known_issues.md>) · [overview ↑](<_index.md>) · section 5/5 of [Security cache concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section lists best practices to optimize security workflow.

### User management during nonpeak hours

Given the high-level invalidation nature of security caches (database/server level), perform security DDLs during nonbusiness hours when the server load is low. If a security cache invalidation occurs during heavy workloads, there can be a noticeable performance impact on the entire server as the security caches are repopulated.

### Use single transactions for permission modifications

Performing multiple security Data Definition Language (DDL) operations within the same transaction can significantly increase the chance of encountering deadlocks with other active connections To mitigate this risk, it's recommended to avoid executing multiple security DDLs in a single transaction. Instead, execute security-related DDL operations in separate transactions to minimize lock contention.

## Related content

- [Get started with Database Engine permissions](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/getting-started-with-database-engine-permissions)
