---
id: "TOOLS/Databricks/Unity_Catalog/03_Compute_and_Isolation/Volumes_and_Table_Types"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Volumes, Managed and External Tables

**L4 Advanced** · [↑ Compute, Isolation and Managed Data](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog distinguishes managed from external tables and adds volumes for governed non-tabular files, so every byte in the lakehouse has an owner, a path policy and a lifecycle.

### 1. The big picture
Tables hold structured data; but pipelines also handle CSV drops, images, PDFs, model files and libraries. Volumes extend UC governance to those files. Understanding managed vs external for both tables and volumes decides who controls storage layout, what DROP does, and how other systems may touch the data.

### 2. Core concepts and vocabulary
- **Managed table** — UC chooses the location under the managed storage root; DROP deletes data (recoverable with `UNDROP` for a period).
- **External table** — you choose the path (external location); DROP removes metadata only.
- **Foreign table** — table federated from an external system (Lakehouse Federation).
- **Managed volume** — UC-managed file container.
- **External volume** — volume over an external location path.
- **Volume path** — `/Volumes/<catalog>/<schema>/<volume>/<path>`.
- **Streaming table / materialized view** — pipeline-managed table types.
- **Predictive optimization** — automatic maintenance for managed tables.
- **Delta / Iceberg support** — managed tables default to Delta; Iceberg interoperability via UniForm or managed Iceberg.

### 3. How it works, step by step
1. Choose the storage root hierarchy: metastore → catalog → schema managed location.
2. `CREATE TABLE` without `LOCATION` makes a managed table in that root, with UC-chosen directory names.
3. `CREATE TABLE … LOCATION` under an external location makes an external table.
4. `CREATE VOLUME` (managed) or `CREATE EXTERNAL VOLUME … LOCATION` for file storage.
5. Access: tables via SQL; volumes via `/Volumes` paths in Spark, Python, `dbutils`, shell or REST.
6. Lifecycle: managed assets are cleaned up by UC on drop; external assets leave files behind.

| Type | Location chosen by | DROP effect | Use when |
|---|---|---|---|
| Managed table | UC | deletes data | default for Databricks-owned data |
| External table | you | metadata only | other systems also read/write the files |
| Managed volume | UC | deletes files | landing, scratch files, artifacts |
| External volume | you | metadata only | existing file stores |

### 4. Worked example
```sql
CREATE VOLUME prod.landing.orders_files;                         -- managed volume
CREATE EXTERNAL VOLUME prod.landing.partner_drop
  LOCATION 'abfss://drop@acct.dfs.core.windows.net/partners/';

COPY INTO prod.bronze.orders
FROM '/Volumes/prod/landing/orders_files/' FILEFORMAT = JSON;

CREATE TABLE prod.silver.orders AS SELECT * FROM prod.bronze.orders;     -- managed
CREATE TABLE prod.ext.legacy_orders LOCATION 'abfss://lake@acct.dfs.core.windows.net/legacy/orders/';  -- external

DROP TABLE prod.silver.orders;
UNDROP TABLE prod.silver.orders;     -- within the retention window
```
Reading it: files arrive in a governed volume and are loaded into tables; dropping a managed table can be reversed shortly after, whereas dropping the external table leaves the lake path untouched.

### 5. Under the hood
Managed locations use UC-generated, opaque directory names so external tools can't rely on layout; access is mediated, enabling features like predictive optimization and automatic file cleanup. Volumes present a FUSE-style path so non-Spark tools can use local-file semantics while UC still checks `READ VOLUME`/`WRITE VOLUME`. External entities require the external location to exist, with no overlap with managed roots.

### 6. Performance and design implications
- Prefer managed tables unless other systems write directly to the data.
- Don't store tabular production data in volumes — use tables for stats, skipping and governance.
- Large file listings in volumes are slow; use Auto Loader for ingestion.
- Put managed roots in the same region as compute.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE TABLE` (no `LOCATION`) | managed table | default |
| `CREATE TABLE … LOCATION` | external table | shared storage |
| `CREATE [EXTERNAL] VOLUME` | file container | non-tabular data |
| `UNDROP TABLE` | recover | accidental drop |
| `READ VOLUME` / `WRITE VOLUME` | privileges | file access |
| `DESCRIBE EXTENDED` | shows type/location | inspection |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Managed — simplicity, auto maintenance | External writers need stable paths |
| External — multi-engine access | You want UC-managed lifecycle |
| Volumes — files, ML artifacts, landing | Data needs SQL semantics (tables) |

### 9. Common mistakes
- External tables by default → inconsistent maintenance → managed first.
- Deleting managed table files by path → corruption → use SQL.
- CSV/Parquet "tables" in volumes queried directly forever → no stats → load to Delta.
- Forgetting drop semantics → surprise data loss or orphaned files.
- Overlapping external locations → errors.

### 10. 🎯 Interview kit
**30-second answer:** Managed tables/volumes live in UC-controlled storage and are deleted on drop; external ones point to your paths and keep files on drop. Volumes bring governance to non-tabular files via `/Volumes` paths.

**Structure a longer answer:** table types → volume types → lifecycle and recovery → selection criteria.

**Likely follow-ups:** *UNDROP?* *Why managed?* *Volume vs table?*

**Signals interviewers look for:** drop semantics and governance of files.

### 11. Check yourself
- [ ] Choose managed vs external for four scenarios.
- [ ] Load files from a volume into a Delta table.
- [ ] Recover a dropped managed table.
- [ ] Explain volume privileges.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › External tables
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Managed Versus External Table
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — E
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Managed tables
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Managed Identity
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Volumes
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Why Use External Tables?
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 6: Data Modeling and Storage › Utilizing Structured and Unstructured Data Storage Options
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 4Creating Delta Tables › CHAPTER 4Creating Delta Tables(#contents.xhtmlch04a)
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 6: Data Modeling and Storage › Unstructured Data Storage

