---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/flows_replace_where/01_Requirements_Create_a_REPLACE_WHER"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# REPLACE WHERE flows for standalone streaming tables - Requirements + Create a REPLACE WHERE flow

[← overview](<_index.md>) · [Backfill historical data →](<02_Backfill_historical_data.md>) · section 1/5 of [REPLACE WHERE flows for standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use REPLACE WHERE flows to recompute and overwrite a specific subset of a standalone streaming table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

REPLACE WHERE flows have the following requirements:

- Databricks recommends Unity Catalog and serverless compute. [Incremental refresh](#incremental-refresh) is only supported on serverless compute.

## When to use REPLACE WHERE flows

Use REPLACE WHERE flows for the following scenarios:

- **Incremental batch processing without streaming semantics**: Process new rows in batches without managing streaming concepts such as watermarks.
- **Selective reprocessing**: Recompute only rows that match a predicate while leaving all other rows untouched.
- **Scenarios beyond standard materialized view capabilities**:
  - Target tables with longer retention than the source
  - Preventing recomputation when a dimension table changes
  - Schema evolution without recomputing entire history

Use the `FLOW REPLACE WHERE` clause inline with `CREATE OR REFRESH STREAMING TABLE`:

```sql
CREATE OR REFRESH STREAMING TABLE orders_enriched
SCHEDULE EVERY 1 DAY
FLOW REPLACE WHERE date >= date_add(current_date(), -7) BY NAME
SELECT
  o.order_id,
  o.date,
  o.region,
  p.product_name,
  o.qty,
  o.price
FROM orders_fct o
JOIN product_dim p
  ON o.product_id = p.product_id;
```

During refresh, all rows in the target table that match the predicate are deleted, the source query is recomputed for that same predicate range, and the new results are inserted. In this example, all rows from the last 7 days are deleted from `orders_enriched` and recomputed using the source query.

Alternatively, use the long-form `CREATE FLOW` syntax to define the streaming table and the REPLACE WHERE flow in separate statements:

```sql
CREATE STREAMING TABLE orders_enriched;

CREATE FLOW orders_enriched AS
INSERT INTO orders_enriched BY NAME
REPLACE WHERE date >= date_add(current_date(), -7)
SELECT
  o.order_id,
  o.date,
  o.region,
  p.product_name,
  o.qty,
  o.price
FROM orders_fct o
JOIN product_dim p
  ON o.product_id = p.product_id;
```

Both forms are equivalent. For the full `CREATE FLOW` reference, see [CREATE FLOW (pipelines)](<../../07_Data_Engineering/ldp_sql_ref_create_flow/_index.md>).

You don't need to add the predicate to the source query. The pipeline engine automatically applies it when reading from the source.

Note

`BY NAME` is required. It ensures columns are matched by name rather than position.
