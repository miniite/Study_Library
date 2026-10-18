---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache/01_Purpose"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts - Purpose

[← overview](<_index.md>) · [No cache workflow →](<02_No_cache_workflow.md>) · section 1/5 of [Security cache concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine organizes a hierarchical collection of entities, known as securables, which can be secured with permissions. The most prominent securables are servers and databases, but permissions can also be set at a finer level. SQL Server controls the actions of principals on securables by ensuring they have the appropriate permissions.

The following diagram shows that a user, Alice, has a login at the server level, and a three different users mapped to the same login at each different database.

![Diagram represents that Alice can have one login at the server level and three different users mapped to the same login in each of the different databases.](<../../../_media/logins_and_users_5b5ec9.png>)

To optimize the authentication process, SQL Server uses a security cache.
