---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/mssql_database_operations/02_Database_Object_Search"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database operations - Database Object Search

[← Database management](<01_Database_management.md>) · [Backup database →](<03_Backup_database.md>) · section 2/6 of [Database operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to manage databases, search objects, back up and restore databases, and import flat files using the MSSQL extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Object Search feature lets you quickly find tables, views, functions, and stored procedures across your databases. You can search by name, filter by object type or schema, and run common actions directly from the results list.

### Open Database Object Search

1. In the **Connections** view, right-click a server or database node.

1. Select **Search Database Objects**.

   ![Screenshot of the Search Database Objects option in the Object Explorer context menu.](<../../../_media/open_search_db_objects_d73243.png>)

### Search and filter

In the Database Object Search view, type an object name (partial matches work) or use type prefixes to narrow your search:

- `t:` for tables
- `v:` for views
- `f:` for functions
- `sp:` for stored procedures

For example, `t:Customer` or `sp:GetOrders`.

You can also switch databases from the dropdown list, filter by type or schema, and refresh results.

![Screenshot of the database object search view with search results and filter options.](<../../../_media/database_object_search_view_4cd569.png>)

### Actions

Each result row includes an **Actions** menu (**...**) with common operations such as scripting options, **Edit Data**, **Modify Data**, and **Copy Object Name**.

![Screenshot of the actions menu for a database object search result.](<../../../_media/database_object_search_actions_bc1cec.png>)
