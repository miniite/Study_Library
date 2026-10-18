---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_tags/03_View_query_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query tags - View query tags

[← Set query tags from tools and connectors](<02_Set_query_tags_from_tools_and_conn.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Query tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Apply custom key-value query tags to SQL workloads for grouping, filtering, and cost attribution on Databricks SQL warehouses and Lakehouse//RT compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query the `system.query.history` table to view query tags. You can group and filter by key or key-value pair.

```sql
SELECT statement_id, query_tags, executed_by, start_time
FROM system.query.history
WHERE MAP_CONTAINS_KEY(query_tags, 'team')
  AND query_tags['team'] = 'engineering'
ORDER BY start_time DESC
LIMIT 100;
```

Key-only tags appear with a `null` value. To filter for a key-only tag:

```sql
WHERE MAP_CONTAINS_KEY(query_tags, 'key') AND query_tags['key'] IS NULL
```

For more information, see [Query history system table reference](<../../25_Administration/query_history/_index.md>).
