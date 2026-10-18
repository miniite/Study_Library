---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/mssql_database_operations/01_Database_management"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database operations - Database management

[← overview](<_index.md>) · [Database Object Search →](<02_Database_Object_Search.md>) · section 1/6 of [Database operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to manage databases, search objects, back up and restore databases, and import flat files using the MSSQL extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MSSQL extension provides dialogs for creating, renaming, and dropping databases directly from the **Object Explorer**.

### Create a database

1. In the **Connections** view, right-click a SQL Server instance node.

1. Select **Create Database**.

1. In the **Create Database** dialog, enter the following information:

   - **Database Name**: Specify the name for the new database.
   - **Owner**: Choose the database owner (defaults to `<default>`).

1. (Optional) Expand **Advanced Options** to configure collation, recovery model, compatibility level, and containment type.

1. Select **Create** to create the database, or select **Script** to generate the equivalent Transact-SQL (T-SQL) script.

   ![Screenshot of the Create Database dialog with database name and advanced options.](<../../../_media/create_database_d5ae0f.png>)

After you create the database, it appears in the server's **Databases** list.

### Rename a database

1. In the **Connections** view, right-click a database node.

1. Select **Rename Database**.

1. In the inline input box, enter the new name and press **Enter** to confirm, or press **Escape** to cancel.

   ![Screenshot of the Rename Database inline input prompt.](<../../../_media/rename_database_e9f3d6.png>)

### Drop a database

1. In the **Connections** view, right-click a database node.

1. Select **Drop Database**.

1. In the **Drop Database** dialog, review the database details (name, owner, and status).

1. (Optional) Select additional options:

   - **Drop active connections**: Terminates all active connections to the database before dropping.
   - **Delete backup and restore history**: Removes the backup and restore history for the database.

1. Select **Drop** to permanently delete the database, or select **Script** to generate the equivalent T-SQL script.

   ![Screenshot of the Drop Database dialog showing database details and drop options.](<../../../_media/drop_database_a27225.png>)

> **Important**
> Dropping a database is irreversible. Make sure you have a backup before proceeding.
