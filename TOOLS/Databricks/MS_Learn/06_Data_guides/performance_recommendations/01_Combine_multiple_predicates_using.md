---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations/01_Combine_multiple_predicates_using"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations - Combine multiple predicates using the `AND` operator

[← overview](<_index.md>) · [Set the size of batches fetched from the remote database →](<02_Set_the_size_of_batches_fetched_fr.md>) · section 1/5 of [Lakehouse Federation performance recommendations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Runtime tries to push down predicates to the remote database engine to reduce the number of records being fetched through the network. If a predicate cannot be pushed down, the query executed on the remote database engine excludes the predicate, so filtering has to be done using Databricks Runtime. However, if a certain part of the filter cannot be pushed down, another part of the filter can still be pushed down if they are joined by the `AND` operator.

### Filter with a non-pushable predicate

Run the following query in a notebook or the Databricks SQL query editor to filter records by name using the `ILIKE` expression:

```sql
SELECT * FROM foreign_catalog.schema.table WHERE name ILIKE 'john'
```

The `ILIKE` expression can't be pushed down to the remote database (for example, MySQL) because there is no appropriate translation. Filtering has to be done using Databricks Runtime.

The query sent to the remote database returns all records:

```sql
SELECT * FROM catalog.schema.table
```

### Filter with pushable and non-pushable predicates

Run the following query in a notebook or the Databricks SQL query editor to filter records by both name and date:

```sql
SELECT * FROM foreign_catalog.schema.table WHERE name ILIKE 'john' AND date > '2025-05-01'
```

The `ILIKE` expression can't be pushed down to the remote database (for example, MySQL) because there is no appropriate translation, but date comparison can be pushed down. Name filtering still has to be done using Databricks Runtime, but date comparison reduces the number of records being fetched.

The query sent to the remote database returns a subset of records:

```sql
SELECT * FROM catalog.schema.table WHERE date > '2025-05-01'
```

## Check which query will run on the remote database

To see which query will be sent to the remote database, run the [EXPLAIN FORMATTED](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain) command.

Important

The actual query might differ from the query in the `EXPLAIN FORMATTED` output because of [adaptive query execution](<../../21_Tables/aqe/_index.md>).
