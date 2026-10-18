---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/register_uc/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register a Lakebase database in Unity Catalog - Limitations

[← Unregister a database](<04_Unregister_a_database.md>) · [overview ↑](<_index.md>) · section 5/5 of [Register a Lakebase database in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Register your Lakebase database in Unity Catalog to enable unified governance and cross-source queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Read-only access*: Catalogs registered from Lakebase databases are read-only. You can't modify data through Unity Catalog queries.

*Serverless compute required*: You can only query a registered Lakebase catalog using a serverless SQL warehouse or serverless compute for notebooks and jobs. Pro and classic SQL warehouses and classic compute aren't supported.

*Single database per catalog*: Each Unity Catalog catalog represents one Lakebase database. To expose multiple databases, register each one separately.

*Metadata sync*: Unity Catalog caches metadata to reduce Postgres requests. New objects may not appear immediately. Click ![Refresh Schema Icon](<../../_media/refresh_schema_icon_9df5d4_c63ab7.png>) to trigger a full refresh.

*Branched database registration not supported*: You can't register a branched database as a separate Unity Catalog catalog. When you create a branch from a database that is already registered in Unity Catalog, the branch inherits the parent's registration metadata. This causes new catalog registration to fail.

## Additional resources

- [Manage databases](<../manage_databases.md>)
- [Learn about branches](<../branches/_index.md>)
- [Query with the SQL Editor](<../sql_editor.md>)
