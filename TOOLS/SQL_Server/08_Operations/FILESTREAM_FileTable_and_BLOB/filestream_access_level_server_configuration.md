---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_access_level_server_configuration"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/filestream-access-level-server-configuration-option"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Server configuration: filestream access level

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/filestream-access-level-server-configuration-option)

<!-- explainer:start -->
> **From Microsoft Learn** - Become familiar with the filestream_access_level option. See how it changes the FILESTREAM access level for an instance of SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/filestream-access-level-server-configuration-option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/filestream-access-level-server-configuration-option); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Use the `filestream access level` option to change the FILESTREAM access level for this instance of SQL Server.

Before this option has any effect, the Windows administration settings for FILESTREAM must be enabled. You can enable these settings when you install SQL Server or by using SQL Server Configuration Manager.

| Value | Definition |
| --- | --- |
| `0` | Disables FILESTREAM support for this instance. |
| `1` | Enables FILESTREAM for Transact-SQL access. |
| `2` | Enables FILESTREAM for Transact-SQL and Win32 streaming access. |
| `3` | Enables FILESTREAM for Transact-SQL, Win32 streaming access, and remote clients. |

## Remarks

If you plan on using FILESTREAM in a local environment only, you don't need to enable remote access.

## Related content

- [SQL Server installation guide](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server)
- [Enable and configure FILESTREAM](<enable_and_configure_filestream.md>)
