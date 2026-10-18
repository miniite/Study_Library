---
id: "TOOLS/Databricks/MS_Learn/25_Administration/governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/governed-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/governed-tags)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to read and query the governed tags system table to identify which tags in your account are governed.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/governed-tags](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/governed-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page describes the governed tags system table schema and includes sample queries. The table contains a record for each [governed tag](<../27_Unity_Catalog/governed_tags/_index.md>) key in your account, including customer-created and system-generated tags. Use it to programmatically determine which tags in your account are governed.

**Table path**: `system.tags.governed_tags`

The governed tags system table contains the current snapshot of all governed tag definitions, including deleted ones. When a governed tag is deleted, its `deleted_at` timestamp is populated. To get the current list of governed tags, filter to rows where `deleted_at` is `null`. See [Get the governed tags for the account](#latest).

## Governed tags table schema

The governed tags system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this governed tag belongs to. | `7af234db-66d7-4db3-bbf0-956098224879` |
| `id` | string | The ID of the governed tag, which is used for permission management. | `ca886134-876c-4671-a38b-332edf48c602` |
| `tag_key` | string | The name of the governed tag key. | `system.certification_status` |
| `deleted_at` | timestamp | The time when the governed tag was deleted. `null` if the tag is not deleted. | `2025-02-20T23:26:27.655Z` |
| `change_time` | timestamp | The time when the governed tag was most recently changed. | `2025-02-20T23:26:27.655Z` |

The primary key is `account_id` combined with `id`.

## Example queries

Replace parameter values with your own before running.

### Get the governed tags for the account

Filter out deleted tags to get the current list of governed tags for your account:

```sql
SELECT
  account_id,
  id,
  tag_key,
  change_time
FROM system.tags.governed_tags
WHERE deleted_at IS NULL;
```

Use the result set as the canonical list of current governed tags for the account.

### Identify which tag assignments are governed

Join the governed tags with the [column tags](<../06_Data_guides/tags/_index.md>) in the information schema to determine which Unity Catalog tag assignments use a governed tag key:

```sql
WITH governed_tags AS (
  SELECT account_id, id, tag_key
  FROM system.tags.governed_tags
  WHERE deleted_at IS NULL
),
assignments AS (
  SELECT
    catalog_name, schema_name, table_name, column_name, tag_name, tag_value
  FROM system.information_schema.column_tags
)
SELECT
  a.catalog_name,
  a.schema_name,
  a.table_name,
  a.column_name,
  a.tag_name,
  a.tag_value,
  CASE WHEN g.tag_key IS NOT NULL THEN TRUE ELSE FALSE END AS is_governed
FROM assignments a
LEFT JOIN governed_tags g
  ON a.tag_name = g.tag_key;
```

Each column tag assignment includes `is_governed = true` when its tag key matches a governed tag key.
