---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_using/03_Create_a_REPLACE_USING_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partial snapshot replacement with REPLACE USING flows - Create a REPLACE USING flow

[← When to use REPLACE USING flows](<02_When_to_use_REPLACE_USING_flows.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [Partial snapshot replacement with REPLACE USING flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use REPLACE USING flows in Lakeflow pipelines to replace all rows matching key columns from a stream of partial snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define REPLACE USING flows in either SQL or Python.

Note

For standalone streaming tables, see [Apply partial snapshot replacement with REPLACE USING flows](<../../09_Data_warehousing/streaming/_index.md>) for syntax differences.

### SQL

Use the `FLOW REPLACE USING` clause inline with `CREATE STREAMING TABLE`:

```sql
CREATE STREAMING TABLE payments_current
FLOW REPLACE USING (payment_id) SEQUENCE BY payment_date BY NAME
SELECT payment_id, booking_id, status, payment_date
FROM STREAM(samples.wanderbricks.payments);
```

Alternatively, use the long-form `CREATE FLOW` syntax:

```sql
CREATE STREAMING TABLE payments_current;

CREATE FLOW payments_flow AS
INSERT INTO payments_current BY NAME
REPLACE USING (payment_id) SEQUENCE BY payment_date
SELECT payment_id, booking_id, status, payment_date
FROM STREAM(samples.wanderbricks.payments);
```

Note

`BY NAME` is required in SQL. It matches columns by name rather than position.

### Python

Declare the table and the flow together with `@dp.table`:

```python
from pyspark import pipelines as dp

@dp.table(name="payments_current", replace_using=["payment_id"], sequence_by="payment_date")
def payments_current():
  return spark.readStream.table("samples.wanderbricks.payments")
```

Alternatively, target an existing streaming table with `@dp.replace_flow`:

```python
from pyspark import pipelines as dp

dp.create_streaming_table("payments_current")

@dp.replace_flow(target="payments_current", replace_using=["payment_id"], sequence_by="payment_date")
def payments_flow():
  return spark.readStream.table("samples.wanderbricks.payments")
```

`replace_using` is a list of key columns. `sequence_by` is a column name or a `Column` expression, and is required whenever `replace_using` is set.

## Sequencing and out-of-order data

The `SEQUENCE BY` column makes the result independent of the order in which updates arrive. A row is applied to a key only if its sequence is greater than the sequence already stored for that key, so a late or replayed row that is older than the current value is ignored. Keys not present in an update are left untouched.

Follow these practices so replacement behaves predictably:

| Practice | Reason |
| --- | --- |
| Use a sequence that strictly increases per key version, such as a timestamp, version number, or log offset. | Two rows with the same key and the same sequence are both kept, which results in duplicate rows for that key. |
| Use a non-null sequence. | A null sequence can lead to undefined behavior. |

## Expectations

REPLACE USING flows support expectations. `warn` and `fail` behave as they do on other flows: `warn` keeps violating rows and records the violation, and `fail` stops the update. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

A `drop` expectation treats a violating row as if the source never produced it. The dropped row doesn't replace, delete, or modify matching keys in the target table:

- Dropping happens before deduplication, so the flow keeps the latest valid version for the key.
- If every incoming row for a key is dropped, the key's existing rows are left untouched.
- Because a dropped row sets no sequence floor, a later valid update still lands even if its sequence is lower than the dropped row's.

## Supported operations

The following operations are supported in the flow's query:

- Column projection: select or reorder a subset of columns.
- Filters with `WHERE`.
- Scalar expressions, such as `CAST`, arithmetic, and `CASE`.
- Deduplication with `SELECT DISTINCT`.
- Row limits with `LIMIT`.
- Generator functions, such as `EXPLODE` and `POSEXPLODE`.
- Unions of two streaming sources with `UNION ALL`.
- Stream-static joins: inner and left outer, with the stream on the left side.
- Stream-stream inner joins.

The following operations require additional configuration:

- Time-based windows, such as `window(ts, '5 minutes')`, require a watermark.
- Stream-stream outer joins require a watermark and a time-range condition.

## Limitations

REPLACE USING flows have the following limitations:

- REPLACE USING supports a single flow per target table. Combining REPLACE USING with another flow type on the same target isn't supported.
- The target table must be created within the pipeline.

The following operations aren't supported in the flow's query:

- Aggregations, such as `SUM`, `COUNT`, and `GROUP BY`.
- Window functions other than time-based windows, such as `ROW_NUMBER() OVER (...)`, even with a watermark.
- Sorting with `ORDER BY`.
- Set operations, such as `INTERSECT` and `EXCEPT`.
- Unions that mix a streaming source with a non-streaming source.
- Reading from a non-streaming source, such as `spark.range()`.
- Full and right outer stream-static joins.
