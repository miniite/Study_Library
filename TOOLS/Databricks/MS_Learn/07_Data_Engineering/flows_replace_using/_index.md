---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_using"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partial snapshot replacement with REPLACE USING flows

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using)

<!-- explainer:start -->
> **From Microsoft Learn** - Use REPLACE USING flows in Lakeflow pipelines to replace all rows matching key columns from a stream of partial snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

REPLACE USING flows in Lakeflow pipelines keep a table up to date from a stream of partial snapshots. They replace all rows that match the specified key columns and leave the rest of the table unchanged. They fit sources that periodically send a full set of rows for a key, such as files reloaded when their contents change.

A `SEQUENCE BY` column orders the updates so the result is correct even when updates arrive out of order. For each key, the highest sequence wins, and a lower-sequence row never overwrites a higher one already in the target. Rows that share the same key and the same sequence are appended rather than replaced.

## Sections (read in order)

1. [How REPLACE USING works](<01_How_REPLACE_USING_works.md>)
2. [When to use REPLACE USING flows](<02_When_to_use_REPLACE_USING_flows.md>)
3. [Create a REPLACE USING flow](<03_Create_a_REPLACE_USING_flow.md>)
4. [Examples](<04_Examples.md>)
