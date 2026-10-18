---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/02_Availability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Availability

[← What is optimized locking?](<01_What_is_optimized_locking.md>) · [Enable and disable →](<03_Enable_and_disable.md>) · section 2/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the availability and the enabled state of optimized locking across SQL platforms.

| Platform | Available | Enabled by default |
| --- | --- | --- |
| Azure SQL Database | Yes | Yes (always enabled) |
| SQL database in Microsoft Fabric | Yes | Yes (always enabled) |
| Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup> | Yes | Yes (always enabled) |
| Azure SQL Managed Instance<sup>[2025](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#sql-server-2025-update-policy)</sup> | Yes | Yes (always enabled) |
| Azure SQL Managed Instance<sup>[2022](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#sql-server-2022-update-policy)</sup> | No | N/A |
| SQL Server 2025 (17.x) | Yes | No (can be enabled per database) |
| SQL Server 2022 (16.x) and older versions | No | N/A |
