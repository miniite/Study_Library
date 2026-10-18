---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/09_Support_for_I_O_issues"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Support for I/O issues

[← Cache considerations and SQLIOSim](<08_Cache_considerations_and_SQLIOSim.md>) · [File system configuration →](<10_File_system_configuration.md>) · section 9/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft fully supports SQL Server and SQL Server-based applications, but the device manufacturer is responsible for support when the I/O solution causes problems. Symptoms include, but aren't limited to:

- Database corruption
- Backup corruption
- Unexpected data loss
- Missing transactions
- Unexpected I/O performance variances

> **Note**
> Microsoft doesn't certify or validate that third-party hardware or software products work with SQL Server. Microsoft publishes environmental requirements, including I/O subsystem and caching system requirements, to support transactional semantics. Third-party vendors are responsible for verifying that their products meet these requirements. If a problem occurs in a configuration that includes a third-party product, SQL Server support might ask you to reproduce the issue without the third-party product before continuing the investigation.

For more information, see:

- [Write pages in the Database Engine](<../../Pages_and_Extents/writing_pages.md>)
- [Read data pages in the Database Engine](<../../Pages_and_Extents/reading_pages.md>)
