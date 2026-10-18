---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_odbc_generic"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data with ODBC generic types

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic)

<!-- explainer:start -->
> **From Microsoft Learn** - PolyBase in SQL Server allows you to connect to compatible data sources through the ODBC connector. Install the ODBC driver and create external tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

PolyBase starting in SQL Server 2019 allows you to connect to ODBC-compatible data sources using the ODBC connector. Beginning with SQL Server 2025 (17.x), this feature is available on Linux.

This article demonstrates how to create configuring connectivity using an ODBC data source. The guidance provided uses one specific ODBC driver as an example. Check with your ODBC provider for specific examples. Reference the ODBC driver documentation for your data source to determine the appropriate connection string options. The examples in this article might not apply to any specific ODBC driver.

## Sections (read in order)

1. [Prerequisites + Install the ODBC driver](<01_Prerequisites_Install_the_ODBC_dri.md>)
2. [Create dependent objects in SQL Server](<02_Create_dependent_objects_in_SQL_Se.md>)
3. [Create an external table](<03_Create_an_external_table.md>)
