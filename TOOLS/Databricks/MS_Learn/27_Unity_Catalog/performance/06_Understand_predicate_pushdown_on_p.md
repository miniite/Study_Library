---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/06_Understand_predicate_pushdown_on_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Understand predicate pushdown on protected tables

[← Keep lookup tables small](<05_Keep_lookup_tables_small.md>) · [Avoid regex masking on large text fields →](<07_Avoid_regex_masking_on_large_text.md>) · section 6/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Predicate pushdown is a performance optimization where the engine pushes your filter conditions to the storage layer. This allows the engine to skip entire partitions of data that don't match your query, significantly reducing I/O and speeding up execution.

For tables protected by row filters and column masks, this optimization is more complex. This is the most common source of performance issues with protected tables, and the most difficult to address, because policy authors can't control what queries users run against protected tables.

### How the `SecureView` barrier affects predicate pushdown

Both ABAC and [table-level row filters and column masks](<../manually_apply/_index.md>) use a `SecureView` barrier to prevent predicates with side effects from being pushed across the policy boundary. This protects against side-channel data leakage, but it can also block partition pruning and liquid clustering optimizations, which can force full table scans. This applies even when the policy UDF resolves to a constant `true` (meaning no rows are actually filtered). The presence of a policy on a table introduces the `SecureView` barrier.

### Filters affected by the barrier

Generally, the optimizer can push only side-effect-free predicates through the `SecureView` barrier.

- **Pushed down (fast)**: Simple equality comparisons (`WHERE col = 'value'`) and basic range comparisons (`WHERE col > 100`). These are free of side effects and do not risk leaking data.
- **Blocked (slower)**: Predicates that call functions (`WHERE date_format(col, 'yyyy-MM-dd') = '1995-07-29'`) or introduce implicit type casts. These are kept above the `SecureView` barrier, meaning the engine must scan the table before applying the filter.

The following example shows the difference. Consider a table with a partition key on `o_orderdate` and a query that filters using `date_format`:

```sql
EXPLAIN SELECT * FROM orders
WHERE date_format(o_orderdate, 'yyyy-MM-dd') = '1995-07-29'
```

Without a policy, the `date_format` predicate appears in `PartitionFilters` inside the `PhotonScan` node, which means partition pruning is active:

```
+- PhotonScan parquet orders[...]
   PartitionFilters: [isnotnull(o_orderdate),
   (date_format(cast(o_orderdate as timestamp), yyyy-MM-dd, ...))]
```

With a policy (even one that always returns `true`), the `SecureView` barrier blocks the predicate. It moves to a `PhotonFilter` above the scan instead of staying in `PartitionFilters`, which results in a full table scan:

```
+- PhotonFilter (date_format(cast(o_orderdate as timestamp),
   yyyy-MM-dd, ...) = 1995-07-29)
    +- PhotonSecureView orders
        +- PhotonScan parquet orders[...]
           PartitionFilters: [isnotnull(o_orderdate)]
```

A simpler predicate like `WHERE o_orderdate = '1995-07-29'` has no side effects and can still be pushed down even with the `SecureView` barrier in place:

```
+- PhotonSecureView orders
    +- PhotonScan parquet orders[...]
       PartitionFilters: [isnotnull(o_orderdate),
       (o_orderdate = 1995-07-29)]
```

Use simple equality predicates on protected tables when possible. For exempt users, use the `EXCEPT` clause in the policy to eliminate the `SecureView` barrier entirely, which restores full predicate pushdown.

## Reuse column masks where possible

Applying many distinct column masks to a single table compounds the per-column cost. Mask only columns that contain truly sensitive data.

When multiple columns require the same transformation (for example, redacting to `NULL` or replacing with a fixed string), reuse the same masking function rather than creating a separate function per column.

Azure Databricks recognizes policies that reference the same UDF with the same arguments as the same effective mask, so reusing functions avoids unnecessary overhead.
