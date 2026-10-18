---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_tags/01_Requirements_How_query_tags_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query tags - Requirements + How query tags work

[← overview](<_index.md>) · [Set query tags from tools and connectors →](<02_Set_query_tags_from_tools_and_conn.md>) · section 1/4 of [Query tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Apply custom key-value query tags to SQL workloads for grouping, filtering, and cost attribution on Databricks SQL warehouses and Lakehouse//RT compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use query tags, you must have the following:

- You must have access to the `query_tags` column in the `system.query.history` table. If you don't have access, contact your account admin. See [Query history system table reference](<../../25_Administration/query_history/_index.md>).
- Your connector or driver must meet a minimum version requirement. See the specific tool or connector section in [Set query tags from tools and connectors](#tools) for version details.
- **Databricks SDK for Python**: Minimum version 0.86.0 for query tag support.

Query tags are scoped to [Databricks SQL sessions](<../sessions.md>). You can set them at session level or statement level:

- **Session-level tags** apply to all subsequent statements in the session. Set them when creating a session using a configuration parameter, or within a session using the `SET QUERY_TAGS` SQL statement.
- **Statement-level tags** apply to a single statement only. Subsequent statements revert to the session-level tags. Statement-level tags are available in the Python Connector (v4.2.6 or above), Node.js Connector (v1.12.0 or above), Go Connector (v1.9.0 or above), and the Statement Execution API.

### Session configuration parameter syntax

Several tools and connectors accept query tags as a session configuration parameter called `query_tags` (or `ssp_query_tags` for Simba-based drivers). The value is a serialized string of key-value pairs, with a colon (`:`) separating keys and values and a comma (`,`) separating pairs.

If a key or value contains a colon (`:`), comma (`,`), or backslash (`\`), escape it with a leading backslash.

The following example specifies tags `team:eng`, `cost_center:701`, a key-only tag `exp`, and a `metadata` tag with a JSON value.

Unescaped intent:

```text
team:eng, cost_center:701, exp, metadata:{"foo":"bar","baz":1}
```

Escaped configuration string:

```text
query_tags = team:eng,cost_center:701,exp,metadata:{"foo"\\:"bar"\\,"baz"\\:1}
```

### SQL statements

Use the `SET QUERY_TAGS` statement to set, read, or remove query tags for the current session. You can use this statement anywhere you can submit SQL to a warehouse, including the SQL editor, notebooks, and dashboards.

For syntax, parameters, and examples, see [SET QUERY\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-conf-mgmt-set-query-tags).
