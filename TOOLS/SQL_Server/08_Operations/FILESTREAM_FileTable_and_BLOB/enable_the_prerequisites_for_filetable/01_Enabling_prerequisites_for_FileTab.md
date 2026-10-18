---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/enable_the_prerequisites_for_filetable/01_Enabling_prerequisites_for_FileTab"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable the prerequisites for FileTable - Enabling prerequisites for FileTable + Enabling FILESTREAM at the instance level

[← overview](<_index.md>) · [Enable nontransactional access at the database level →](<02_Enable_nontransactional_access_at.md>) · section 1/3 of [Enable the prerequisites for FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - To use FileTables, first turn on FILESTREAM, specify a directory, and set certain options and access levels. Learn how to meet all prerequisites.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable](https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Enabling prerequisites for FileTable

To enable the prerequisites for creating and using FileTables, enable the following items:

- **At the instance level:**

  - [Enabling FILESTREAM at the instance level](#BasicsFilestream)

- **At the database level:**

  - [Provide a FILESTREAM filegroup at the database level](#filegroup)
  - [Enable nontransactional access at the database level](#BasicsNTAccess)
  - [Specify a directory for FileTables at the database level](#BasicsDirectory)

FileTables extend the capabilities of the FILESTREAM feature of SQL Server. You have to enable FILESTREAM for file I/O access at the Windows level, and on the instance of SQL Server, before you can create and use FileTables.

### <a id="HowToFilestream"></a> Enable FILESTREAM at the instance level

For information about how to enable FILESTREAM, see [Enable and Configure FILESTREAM](<../enable_and_configure_filestream.md>).

When you call `sp_configure` to enable FILESTREAM at the instance level, you have to set the `filestream_access_level` option to `2`. For more information, see [FILESTREAM access level (server configuration option)](<../filestream_access_level_server_configuration.md>).

### <a id="firewall"></a> Allow FILESTREAM through the firewall

For information about how to allow FILESTREAM through the firewall, see [Configure a Firewall for FILESTREAM Access](<../configure_a_firewall_for_filestream_access.md>).

## Provide a FILESTREAM filegroup at the database level

Before you can create FileTables in a database, the database must have a FILESTREAM filegroup. For more information about this prerequisite, see [Create a FILESTREAM-Enabled Database](<../create_a_filestream_enabled_database.md>).
