---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/sql_server_properties_filestream_tab"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-properties-filestream-tab"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server Properties (FILESTREAM tab)

**Learn page** · `ui-reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-properties-filestream-tab)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to use the FILESTREAM tab of the SQL Server Properties dialog box to enable FILESTREAM for an installation of SQL Server 2019.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-properties-filestream-tab](https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-properties-filestream-tab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) on Windows

Use this page to enable [FILESTREAM](<filestream_sql_server/_index.md>) for this installation of SQL Server.

## Options

#### Enable FILESTREAM for Transact-SQL access

Select to enable FILESTREAM for Transact-SQL access. This control must be checked before the other control options are available.

#### Enable FILESTREAM for file I/O streaming access

Select to enable Win32 streaming access for FILESTREAM.

#### Windows share name

The name of the Windows share for storing FILESTREAM data.

#### Allow remote clients to have streaming access to FILESTREAM data

Select this control to allow remote clients to access this FILESTREAM data on this server.
