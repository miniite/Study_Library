---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/comments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/comments/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add comments to data and AI assets

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/comments/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add comments to Azure Databricks securable objects to assist with data discoverability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/comments/](https://learn.microsoft.com/en-us/azure/databricks/comments/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces comments for data and AI assets and explains how to add them. Comments can help you and other users find and manage the data and AI assets you need.

Comments provide a metadata field for annotating your securable objects. You can add comments to any securable object in Unity Catalog, such as catalogs, schemas, tables, volumes, AI models, and more. You can also add comments to table columns.

After adding comments to a securable object, any user with `BROWSE` privileges can view the comments. This improves data discoverability across your catalog.

You can add comments manually, or you can let Databricks create AI-generated comments for you. AI-generated comments (also known as AI-generated documentation) are available for tables and table columns. See [Add AI-generated comments to Unity Catalog objects](<ai_comments.md>).

When you modify comments for a Unity Catalog table (or a Delta Lake table in the legacy Hive metastore), a `SET TBLPROPERTIES` operation in the table history records the SQL query that was used to define the table comment.

## Requirements

You must meet the following requirements in order to add or edit comments:

- To add or edit comments on a catalog, schema, volume, model, share, recipient, provider, storage credential, external location, or connection, you must be the owner of the object or have the `MANAGE` privilege on the object.
- To add or edit comments on a table or column, you must be the owner or have the following privileges:
  - `MODIFY` and `SELECT` on the table.
  - `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema.
- To add or edit comments on a view or materialized view, you must be the owner of the view. Having the `MANAGE` privilege is insufficient.
- You must use a SQL warehouse or other compute that supports Unity Catalog.
- To use AI-generated comments, your workspace must be enabled for AI-assistive features. See [Add AI-generated comments to Unity Catalog objects](<ai_comments.md>).

## Add and edit comments

You can add comments to securable objects or edit them using SQL commands or Catalog Explorer.

### Catalog Explorer

Important

Saving comments triggers an `ALTER` SQL command, which can disrupt Azure Databricks pipelines and jobs.

1. In the workspace sidebar, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. Search for and select the object you want to comment on.

   Data and AI objects are listed and searchable in the **Catalog** pane. Shares, storage credentials, external locations, and connections are accessible using the menu that opens when you click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon.
3. Add a comment or edit an existing comment.

   - **To add a comment to a table using AI-generated comments**, view the **AI Suggested Comment** in the right pane of the **Overview** tab. It might take a few seconds to appear. Either **Accept** it as-is or **Edit** and save it.
   - **To add a comment to a table column using AI-generated comments**, click the **AI generate** button above the column list. Databricks generates comments for each column. Accept them as-is or edit them. Click the check mark to save the comment.
   - **To add a comment to an object that doesn't support AI-generated comments**, click **Add comment** to add a comment.
   - **To add a comment to a table column without using AI-generated comments**, click the ![Icon to add a column tag or comment](<../_media/add_tag_comment_icon_66ae16_a3f02a.png>) **Add comment** icon in the column row.
   - **If a comment already exists**, it appears in the right pane on the **Overview** tab or below the object name. If it is not AI-generated, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon to edit it.

You can use basic Markdown to style comments in the Catalog Explorer UI. Markdown styling does not render when returned by `DESCRIBE` statements. All basic syntax is supported in Catalog Explorer, except images. For more information, see [Basic Syntax](https://www.markdownguide.org/cheat-sheet/#basic-syntax).

For more information about AI-generated comments, see [Add AI-generated comments to Unity Catalog objects](<ai_comments.md>).

### SQL

You can use a SQL command to add a string literal as a comment to any securable object in Unity Catalog and to tables managed in the legacy Hive metastore. The SQL command you use depends on the object you want to add or edit the comment for:

- To add or update a comment for any existing securable object except table columns, use the `COMMENT ON` command. See [COMMENT ON](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-comment).

  You can also use the `COMMENT` option with the `ALTER <object>` command for the object (for example, `ALTER TABLE`). See the SQL reference article for the `ALTER <object>` command.
- To add or update a column comment for an existing table, use the `ALTER TABLE` command with the `ALTER COLUMN` clause and the `COMMENT` option on the column. See [ALTER TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table) and [ALTER TABLE ... COLUMN clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column).
- To add a comment when you create an object, use the `COMMENT` option with the `CREATE <object>` command. See the SQL reference article for the `CREATE <object>` command that you want to use.
