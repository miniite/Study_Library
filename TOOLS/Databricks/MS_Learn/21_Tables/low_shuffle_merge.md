---
id: "TOOLS/Databricks/MS_Learn/21_Tables/low_shuffle_merge"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/low-shuffle-merge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Low shuffle merge on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/low-shuffle-merge)

<!-- explainer:start -->
> **From Microsoft Learn** - Low shuffle merge speeds up MERGE on Delta Lake tables by skipping shuffles for unmodified rows and preserving data layout. It's on by default.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/low-shuffle-merge](https://learn.microsoft.com/en-us/azure/databricks/optimizations/low-shuffle-merge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake updates a table by rewriting whole data files. When a [MERGE](<../07_Data_Engineering/merge/_index.md>) command updates or deletes a few rows in a file, it must also rewrite every unmodified row in that file. Without low shuffle merge, those unmodified rows pass through the same shuffle stages as the modified rows. This makes `MERGE` slower and scrambles the existing data layout, so later queries also slow down.

Low shuffle merge is the optimized Azure Databricks implementation of `MERGE`. It processes unmodified rows separately from modified rows, without shuffles or other expensive calculations. As a result, `MERGE` shuffles much less data and runs faster.

Low shuffle merge is enabled by default, so you don't need to change your `MERGE` statements to benefit from it. It helps most when a `MERGE` updates a relatively small number of rows in a large table.

## Data layout after a merge

The earlier `MERGE` implementation changed the data layout of unmodified data entirely, which slowed down later operations. Low shuffle merge tries to preserve the existing layout of unmodified rows, including [liquid clustering](<clustering/_index.md>) layout. As a result, performance degrades more slowly after one or more `MERGE` commands, and you need to run `OPTIMIZE` less often.

The layout of updated or newly inserted rows might not be optimal. You might still need to run `OPTIMIZE` on tables with liquid clustering enabled.

For tables that use Z-ordering, low shuffle merge also tries to preserve the existing Z-order layout of unmodified rows. You might still need to run [OPTIMIZE ZORDER BY](<data_skipping.md>) after a `MERGE` operation. Databricks recommends using [liquid clustering](<clustering/_index.md>) for all new tables.
