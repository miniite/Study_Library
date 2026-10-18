---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Tables_Views_and_Catalog_Objects"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Tables, Views and Relational Entities

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Databricks organises data objects in a three-level Unity Catalog namespace (catalog.schema.object), and choosing between managed/external tables and the various view types decides who owns the data, how it's secured and how it's refreshed.

### 1. The big picture
Data engineers constantly create objects: tables for stored data, views for reusable queries, volumes for files. Knowing what each is — and what `DROP` does to the underlying files — prevents accidental data loss and governance gaps. Unity Catalog replaces the legacy two-level Hive metastore naming with `catalog.schema.table`.

### 2. Core concepts and vocabulary
- **Catalog / schema** — top and middle namespace levels; catalogs often map to environments or domains.
- **Managed table** — UC controls the storage location and lifecycle; dropping deletes data (after a retention window for recovery).
- **External table** — you provide the path; dropping removes metadata only.
- **Delta table** — default format with ACID, time travel.
- **View (stored)** — saved query, no data, persists in the metastore.
- **Temporary view** — session-scoped.
- **Global temporary view** — cluster-scoped, accessed via `global_temp`.
- **Materialized view** — stored precomputed result, refreshed by pipeline/schedule.
- **Streaming table** — incrementally loaded table managed by a pipeline.
- **Dynamic view** — view using functions such as `is_account_group_member()` for row/column filtering.
- **CTAS** — `CREATE TABLE … AS SELECT`.
- **Shallow/deep clone** — metadata-only vs full copy of a Delta table.

### 3. How it works, step by step
1. Pick the namespace: `USE CATALOG main; USE SCHEMA sales;` or fully qualify.
2. Create the table: managed (no `LOCATION`) or external (`LOCATION 's3://…'`, requires an external location grant).
3. Populate: CTAS, `INSERT`, `COPY INTO`, streaming write.
4. Expose derived logic via a view; for governed subsets create a dynamic view or use row filters/column masks.
5. For precomputation use materialized views; refresh on schedule.
6. Manage lifecycle: `DESCRIBE EXTENDED`, `ALTER`, `DROP` (managed tables are recoverable with `UNDROP` for a limited time).

| Object | Stores data? | Dropped effect | Typical use |
|---|---|---|---|
| Managed table | yes (UC location) | data deleted | default |
| External table | yes (your path) | data stays | shared/legacy storage |
| View | no | definition removed | reusable query |
| Temp view | no | at session end | scratch |
| Materialized view | yes | removed | precomputed aggregates |
| Volume | files | managed: files deleted | non-tabular files |

### 4. Worked example
```sql
CREATE CATALOG IF NOT EXISTS prod;
CREATE SCHEMA  IF NOT EXISTS prod.sales;

CREATE TABLE prod.sales.orders (order_id BIGINT, customer_id BIGINT, amount DECIMAL(12,2), region STRING);

CREATE VIEW prod.sales.eu_orders AS
SELECT * FROM prod.sales.orders WHERE region = 'EU';

CREATE VIEW prod.sales.orders_secure AS
SELECT order_id, amount,
       CASE WHEN is_account_group_member('pii') THEN customer_id ELSE NULL END AS customer_id
FROM prod.sales.orders;

DESCRIBE EXTENDED prod.sales.orders;     -- Type: MANAGED, Location, Provider: delta
CREATE TABLE prod.sales.orders_dev SHALLOW CLONE prod.sales.orders;
```
Reading it: `DESCRIBE EXTENDED` shows whether a table is managed or external and its storage path. The secure view masks `customer_id` for users outside the `pii` group, so analysts get the view and no access to the base table.

### 5. Under the hood
A table is metadata (schema, location, properties) in the metastore plus files in storage; a Delta table's schema comes from its log. A view stores only the SQL text, expanded at query time with the querying user's access to the base objects (or the owner's, for definer-style secure views — access is checked against the view owner's rights to the underlying tables, letting you grant view access without base access). Managed tables live under the metastore/catalog/schema managed location, so UC controls file layout and can clean up. Shallow clones copy only the log reference, so they are instant but depend on source files.

### 6. Performance and design implications
- Views are not cached; heavy views over big tables recompute each time — materialize if reused often.
- Choose managed tables unless data must stay at an external path.
- Cluster/partition design belongs to the table, not the view.
- Naming conventions per catalog/schema (e.g. `bronze/silver/gold`) simplify permissions.
- Use clones for dev/test copies instead of full copies.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE CATALOG/SCHEMA` | namespaces | setup |
| `CREATE TABLE … [LOCATION]` | managed/external | per ownership |
| `CREATE VIEW` / `CREATE MATERIALIZED VIEW` | derived data | reuse |
| `DESCRIBE EXTENDED`, `SHOW CREATE TABLE` | inspect | debugging |
| `SHALLOW CLONE` / `DEEP CLONE` | copies | dev/test, backup |
| `UNDROP TABLE` | recover managed table | accidental drop |
| Row filters / column masks | fine-grained security | PII |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Managed table — new data owned by the platform | Other systems write to the same path (external) |
| View — logic reuse, security layer | Query is expensive and used often (materialize) |
| Materialized view — repeated aggregates | Need real-time data |

### 9. Common mistakes
- Using external tables by default → inconsistent lifecycle and governance → managed first.
- Dropping a managed table thinking files stay → data gone → check type.
- Granting base-table access instead of a secure view → data leakage → expose views.
- Two-level names in UC code → resolves to wrong catalog → fully qualify.
- Deep-nesting views → slow plans → materialize intermediate results.

### 10. 🎯 Interview kit
**30-second answer:** UC uses catalog.schema.object. Managed tables are owned by UC and data is deleted on drop; external tables point to your path and keep data on drop. Views store queries only; dynamic views and masks enforce security; materialized views store results.

**Structure a longer answer:** namespace → table types → views types → security → lifecycle.

**Likely follow-ups:** *Managed vs external?* *Temp vs global temp view?* *Shallow vs deep clone?*

**Signals interviewers look for:** drop semantics, secure views.

### 11. Check yourself
- [ ] Decide managed vs external for three datasets.
- [ ] Create a view that masks a column by group.
- [ ] Explain what DROP does to each object type.
- [ ] Use a shallow clone for testing.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Chapter 3. Mastering Relational Entities in Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Putting Relational Entities into Practice
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Conclusion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Exploring Views
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Dimensional modeling
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — T
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Data integration
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Definition: Materialized View
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Registering Tables from Files with CTAS
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — The Evolution of Data Architectures › A Brief History of Relational Databases

