---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9/01_Filtering_database_objects_Request"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects - Filtering database objects + Request privileges on an object

[← overview](<_index.md>) · [Explore catalogs →](<02_Explore_catalogs.md>) · section 1/5 of [Explore database objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Filtering database objects

During interactive exploration of database objects with Catalog Explorer, you can use the provided text box to filter results. Matched strings in object names are highlighted, but only among currently visible database objects. For complete search of all database objects, see [Search for workspace objects](<../../05_Workspace_UI/search/_index.md>).

SQL provides similar functionality by optionally specifying a `regex_pattern` clause in conjunction with a `SHOW` statement, such as the following:

```sql
SHOW TABLES IN schema_name LIKE 'sales_*_fy23'
```

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

If access request destinations are configured in Unity Catalog, you can request privileges on objects where you have either the `BROWSE` privilege or a direct URL to the object. You can also request privileges directly from permission denied errors in notebooks and the SQL editor.

If you have `ALL PRIVILEGES` on an object, you cannot request access on behalf of others using Catalog Explorer. Instead, use the [Create Access Requests API](https://docs.databricks.com/api/workspace/rfa/batchcreateaccessrequests).

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, or view.
3. Click **Request permissions**.
4. Select the principals you are requesting access for. You can request access for yourself, service principals, groups, and other users.
5. Select the privileges and optionally add a message to approvers.

   If a redirect URL is configured, you won’t see this form. Instead, you are redirected to the specified URL to complete your request.

   ![Request access to an object.](<../../_media/request_permissions_219723_1c70b6.png>)
6. Click **Request**. A message is sent to the configured approvers with your access request.
