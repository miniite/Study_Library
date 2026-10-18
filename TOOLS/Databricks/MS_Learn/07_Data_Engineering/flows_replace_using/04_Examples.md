---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_using/04_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partial snapshot replacement with REPLACE USING flows - Examples

[← Create a REPLACE USING flow](<03_Create_a_REPLACE_USING_flow.md>) · [overview ↑](<_index.md>) · section 4/4 of [Partial snapshot replacement with REPLACE USING flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use REPLACE USING flows in Lakeflow pipelines to replace all rows matching key columns from a stream of partial snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples read from `samples.wanderbricks.booking_updates`, a sample table of booking state changes that is available in every Unity Catalog-enabled workspace. Each booking appears once per change, so `booking_id` repeats with a new `booking_update_id`. See [Wanderbricks dataset](<../../06_Data_guides/wanderbricks_dataset.md>).

### Example 1: Keep the latest record for each key

Keep only the current state of each booking. The flow keys on `booking_id` and sequences by `booking_update_id`, so the most recent update for a booking replaces its earlier ones. Use AUTO CDC instead when your source is a change feed with explicit insert, update, and delete operations.

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE bookings_current
FLOW REPLACE USING (booking_id) SEQUENCE BY booking_update_id BY NAME
SELECT booking_id, status, total_amount, booking_update_id
FROM STREAM(samples.wanderbricks.booking_updates);
```

#### Python

```python
from pyspark import pipelines as dp

@dp.table(
  name="bookings_current",
  replace_using=["booking_id"],
  sequence_by="booking_update_id"
)
def bookings_current():
  return spark.readStream.table("samples.wanderbricks.booking_updates")
```

This example sequences by `booking_update_id` rather than the `updated_at` timestamp because several updates to the same booking can share a timestamp. Rows that tie on the sequence are appended rather than replaced, which would leave more than one row for those bookings.

### Example 2: Key on more than one column

When a record is identified by a combination of columns, list them all in `REPLACE USING`. Here each booking is identified by `(property_id, booking_id)`, so the flow keeps the current state of every booking per property. If a key column can be null, REPLACE USING matches null to null rather than skipping the row.

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE bookings_by_property
FLOW REPLACE USING (property_id, booking_id) SEQUENCE BY booking_update_id BY NAME
SELECT property_id, booking_id, status, total_amount, booking_update_id
FROM STREAM(samples.wanderbricks.booking_updates);
```

#### Python

```python
from pyspark import pipelines as dp

@dp.table(
  name="bookings_by_property",
  replace_using=["property_id", "booking_id"],
  sequence_by="booking_update_id"
)
def bookings_by_property():
  return spark.readStream.table("samples.wanderbricks.booking_updates")
```

### Example 3: Drop invalid records with an expectation

Add an expectation to keep bad rows out of the target. A dropped row is treated as if the source never produced it: it doesn't replace or delete the matching key, and the flow falls back to the latest valid row for that key. This flow drops updates that don't have a positive `total_amount`.

```python
from pyspark import pipelines as dp

@dp.table(
  name="bookings_validated",
  replace_using=["booking_id"],
  sequence_by="booking_update_id"
)
@dp.expect_or_drop("positive_amount", "total_amount > 0")
def bookings_validated():
  return spark.readStream.table("samples.wanderbricks.booking_updates")
```
