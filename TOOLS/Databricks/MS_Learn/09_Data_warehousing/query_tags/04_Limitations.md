---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_tags/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query tags - Limitations

[← View query tags](<03_View_query_tags.md>) · [overview ↑](<_index.md>) · section 4/4 of [Query tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Apply custom key-value query tags to SQL workloads for grouping, filtering, and cost attribution on Databricks SQL warehouses and Lakehouse//RT compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limits apply to query tags.

### General limits

The following limits apply to all query tags regardless of how they are set.

- Query tags are supported on Databricks SQL warehouses and [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) (Lakehouse//RT) compute. The `query_tags` column is not populated for other compute types.
- Query tags are limited to 10 KB per session. If the total size exceeds this limit, incoming tags are dropped and a `tags_dropped: true` sentinel tag is added.
- Each query supports a maximum of 20 user-specified tags.
- Tag keys and values must not exceed 128 characters.
- Tag keys must not contain the characters `,`, `:`, `-`, `/`, `=`, or `.`.
- Keys starting with `@@` are reserved for internal use.

### Session configuration parameter behavior

When you set tags using session configuration parameters (not SQL), the following additional behavior applies:

- Tags that exceed the 20-tag maximum are discarded and a `tag_truncated: true` sentinel tag is added.
- Tags with keys or values that exceed 128 characters, or keys that contain invalid characters, are discarded and a `tag_invalid: true` sentinel tag is added.

When you set tags using SQL statements, invalid tag keys cause the statement to fail with an error at execution time.
