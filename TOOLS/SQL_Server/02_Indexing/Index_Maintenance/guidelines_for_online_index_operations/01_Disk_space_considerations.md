---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/01_Disk_space_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations - Disk space considerations

[← overview](<_index.md>) · [Performance considerations →](<02_Performance_considerations.md>) · section 1/5 of [Guidelines for online index operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Online index operations require more disk space than offline index operations.

- During index creation and index rebuild operations, additional space is required for the index being built (or rebuilt). Commonly, this additional space is the same as the current space occupied by the index, but it could be greater or smaller depending on the compression used in the current or the rebuilt index.

- In addition, disk space is required for the temporary mapping index. This temporary index is used in online index operations that create, rebuild, or drop a clustered index.

- Dropping a clustered index online requires as much space as creating (or rebuilding) a clustered index online.

For more information, see [Disk space requirements for index DDL operations](<../disk_space_requirements_for_index_ddl_operati.md>).
