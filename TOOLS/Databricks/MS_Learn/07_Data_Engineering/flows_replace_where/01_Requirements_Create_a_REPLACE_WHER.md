---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_where/01_Requirements_Create_a_REPLACE_WHER"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch processing with REPLACE WHERE flows - Requirements + Create a REPLACE WHERE flow

[← overview](<_index.md>) · [Backfill historical data →](<02_Backfill_historical_data.md>) · section 1/4 of [Batch processing with REPLACE WHERE flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use REPLACE WHERE flows in Lakeflow pipelines to recompute and overwrite a specific subset of a table in a batch operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

Define REPLACE WHERE flows in either SQL or Python.

### SQL

Use the `FLOW REPLACE WHERE` clause inline with `CREATE STREAMING TABLE`:

```sql
CREATE STREAMING TABLE orders_enriched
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

Alternatively, use the long-form `CREATE FLOW` syntax:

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

### Python

In Python, the table and the flow are defined in a single statement. The flow inherits the same name as the table:

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F
from pyspark.sql.functions import col

@dp.table(
  replace_where=col("date") >= F.date_sub(F.current_date(), 7)
)
def orders_enriched():
  orders_fct = spark.read.table("orders_fct").select("date", "order_id", "region", "qty", "price", "product_id")
  product_dim = spark.read.table("product_dim")
  return orders_fct.join(product_dim, "product_id")
```

The `replace_where` parameter accepts either a PySpark column expression or a string predicate.

In these examples, all rows from the last 7 days are deleted from `orders_enriched` and recomputed using the source query. You don't need to add the predicate to the source query. The pipeline engine automatically applies it when reading from the source.

Note

`BY NAME` is required in SQL. It matches columns by name rather than position.
