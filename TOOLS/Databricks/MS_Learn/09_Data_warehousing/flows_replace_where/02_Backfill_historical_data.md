---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/flows_replace_where/02_Backfill_historical_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# REPLACE WHERE flows for standalone streaming tables - Backfill historical data

[← Requirements + Create a REPLACE WHERE flow](<01_Requirements_Create_a_REPLACE_WHER.md>) · [Full refresh behavior →](<03_Full_refresh_behavior.md>) · section 2/5 of [REPLACE WHERE flows for standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use REPLACE WHERE flows to recompute and overwrite a specific subset of a standalone streaming table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write historical or corrected rows into the target table outside scheduled refreshes, choose between two mechanisms based on where the historical data lives:

- **Predicate overrides**: Re-run the flow's source query for a one-time predicate range using `REFRESH STREAMING TABLE ... WHERE`. Use when the historical data comes from the same source as the incremental data.
- **DML statements**: Insert into the target table directly, bypassing the flow. Use when the historical data lives in a different source than the incremental data.

### Predicate overrides

Override the flow's `REPLACE WHERE` predicate for a single refresh without modifying the table definition. Predicate overrides are one-time, apply only to that refresh, and don't affect subsequent scheduled refreshes.

Use the `WHERE` clause with `REFRESH STREAMING TABLE`:

```sql
REFRESH STREAMING TABLE orders_enriched WHERE date BETWEEN '2020-01-01' AND '2024-12-31';
```

The flow deletes only rows matching the override predicate and recomputes them from the source. The flow's static predicate is unchanged, so the next scheduled refresh uses the original predicate.

You can combine the override with `SYNC` or `ASYNC`. For example, to start the refresh in the background and return immediately with a link to the pipeline update:

```sql
REFRESH STREAMING TABLE orders_enriched WHERE date >= date_add(current_date(), -30) ASYNC;
```

Note

The `WHERE` clause is only supported on a streaming table created with a `FLOW REPLACE WHERE` clause. Specifying it on any other streaming table returns an error. See [REFRESH (MATERIALIZED VIEW or STREAMING TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full).

### DML statements

Run DML statements directly on the target table to load rows that come from a different source than the flow:

```sql
INSERT INTO orders_enriched
SELECT *
FROM orders_enriched_legacy
WHERE date < '2025-01-01';
```
