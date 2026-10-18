---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_backfill/03_Example_Backfill_an_SCD_target_dur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backfilling historical data with pipelines - Example: Backfill an SCD target during a migration

[← Add a backfill to an AUTO CDC SCD Type 1 table](<02_Add_a_backfill_to_an_AUTO_CDC_SCD.md>) · [overview ↑](<_index.md>) · section 3/3 of [Backfilling historical data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Backfill historical data into streaming tables in Lakeflow pipelines without disrupting ongoing processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common migration scenario is a slowly changing dimension (SCD) table that already exists in a legacy system with years of accumulated history, but whose original change feed is no longer available. Because the original change events are gone, you instead replay the legacy table's own history into the new `AUTO CDC` target one time, then attach a fresh CDC feed going forward. For more about `AUTO CDC` and SCD types, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).

The pattern is a one-time `AUTO CDC` flow into the same streaming table that the ongoing `AUTO CDC` flow targets. An `AUTO CDC` target accepts only `AUTO CDC` flows, so the seed must also be an `AUTO CDC` flow. A plain `INSERT INTO ONCE` append flow into the same table fails validation:

1. **Create the target streaming table** that your `AUTO CDC` flow writes to.
2. **Seed the legacy history one time** with an `AUTO CDC ONCE` flow that reads the legacy SCD table as a stream, sequenced by the legacy validity start column. Replay the legacy rows as change events rather than shaping them yourself. `AUTO CDC` builds the `__START_AT` and `__END_AT` history columns for an SCD Type 2 target, so don't write those columns directly.
3. **Attach the ongoing `AUTO CDC` flow** reading the fresh change feed. `AUTO CDC` resolves ordering per key, so the cutover must hold for each business key individually: every key's first live change must sequence after the last seeded change for that same key. A sequence value that is merely later than the global legacy maximum can still be stale for an individual key, and that key's first live change is then ignored or ordered incorrectly.

The following code creates a streaming table that uses the steps above:

```sql
CREATE OR REFRESH STREAMING TABLE customers_history;

-- One-time seed: replay the legacy history as change events
CREATE FLOW customers_history_seed
AS AUTO CDC ONCE INTO customers_history
FROM stream(legacy.customers_scd2)
KEYS (customer_id)
SEQUENCE BY valid_from
STORED AS SCD TYPE 2;

-- Ongoing live CDC into the same target
CREATE FLOW customers_history_cdc
AS AUTO CDC INTO customers_history
FROM stream(customers_cdc_bronze)
KEYS (customer_id)
SEQUENCE BY change_timestamp
STORED AS SCD TYPE 2;
```

Both flows must agree on their keys, their SCD type, and the data type of their sequencing column. In the preceding example, both flows sequence by a timestamp, which uses a single cutover time to separate the seeded history from the live feed. If the legacy table sequences by a value of a different type than the live feed, cast one of them so the types match.

The same shape works for an SCD Type 1 target: change `STORED AS SCD TYPE 2` to `STORED AS SCD TYPE 1` on both flows, and the target keeps only the current row per key. Before relying on either shape, validate on a sample of keys that the first live change for a seeded key produces exactly one new version and correctly closes the prior one. A per-key sequencing gap usually shows up at that step.

## Additional resources

- [Load and process data incrementally with Lakeflow pipeline flows](<../flows.md>)
- [Use flows in Lakeflow pipelines](<../flow_examples/_index.md>)
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>)
- [append\_flow](<../ldp_python_ref_append_flow.md>)
- [create\_auto\_cdc\_from\_snapshot\_flow](<../ldp_python_ref_apply_changes_from_snapshot.md>)
- [create\_auto\_cdc\_flow](<../ldp_python_ref_apply_changes/_index.md>)
- [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>)
