---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/04_Prioritize_clustering_keys_with_hi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Prioritize clustering keys with hierarchical clustering

[← Choose clustering keys](<03_Choose_clustering_keys.md>) · [Automatic liquid clustering →](<05_Automatic_liquid_clustering.md>) · section 4/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Available in Databricks Runtime 17.1 and above, use hierarchical clustering with `OPTIMIZE` to improve data skipping by prioritizing some clustering keys over others. For example, if you previously partitioned a table by `event_date` and used `ZORDER` on `customer_id`, prioritize `event_date` and set `customer_id` as a standard clustering key.

### How hierarchical clustering works

Hierarchical clustering organizes data by the highest-priority column first, then by each subsequent column in the order you specify. Any remaining clustering keys are standard clustering keys. When you set hierarchical clustering manually, predictive optimization respects the configuration and does not override it.

To configure hierarchical clustering, set the `delta.liquid.hierarchicalClusteringColumns` table property. Every column in the property must also be a clustering key. **The order of columns in the property matters:** the first column has the highest priority.

Hierarchical clustering might improve data skipping for queries that frequently filter on the prioritized columns. Specify columns with low cardinality to maximize data skipping. For multiple hierarchical clustering keys, order them from lower cardinality to higher cardinality.

Warning

Databricks recommends keeping high-cardinality columns as standard clustering keys rather than hierarchical clustering keys. High-cardinality hierarchical clustering keys can reduce clustering effectiveness for lower-priority clustering keys and reduce query performance.

### Create a table

The following example creates a table with four clustering keys. Hierarchical clustering first organizes data by `event_date`, and then by `store_id`. The `customer_id` and `product_id` columns are standard clustering keys.

```sql
CREATE TABLE events (
  event_date DATE,
  store_id BIGINT,
  customer_id BIGINT,
  product_id BIGINT
)
CLUSTER BY (event_date, store_id, customer_id, product_id)
TBLPROPERTIES (
  'delta.liquid.hierarchicalClusteringColumns' = 'event_date,store_id'
);
```

After you write data to the table, `OPTIMIZE` clusters the new data using the specified hierarchy. See [How to trigger clustering](#optimize).

### Configure an existing table

On an existing clustered table, use `ALTER TABLE`, and then run `OPTIMIZE FULL` to recluster all existing data using the specified hierarchy:

```sql
ALTER TABLE events SET TBLPROPERTIES (
  'delta.liquid.hierarchicalClusteringColumns' = 'event_date,store_id'
);

OPTIMIZE events FULL;
```

### Convert a partitioned table

When you [convert a partitioned table to liquid clustering](#convert-partitioned), the partition columns are set as the new hierarchical clustering keys. For example, if a table is partitioned by `(p1, p2)`, the following command converts the table to liquid clustering and uses `p1` and `p2` as hierarchical clustering keys and `c1` and `c2` as standard clustering keys:

```sql
ALTER TABLE table_name
REPLACE PARTITIONED BY WITH CLUSTER BY (p1, p2, c1, c2);
```

You don't need to set the `delta.liquid.hierarchicalClusteringColumns` table property after conversion.

### Revert to standard clustering

To revert to standard clustering, unset the table property:

```sql
ALTER TABLE events UNSET TBLPROPERTIES (
  'delta.liquid.hierarchicalClusteringColumns'
);
```
