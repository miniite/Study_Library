---
id: "TOOLS/Databricks/Unity_Catalog/05_AI_Compliance_and_Adoption/Migrating_from_HMS"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Adopting Unity Catalog and Migrating from HMS

**L4 Advanced** · [↑ AI Governance, Compliance and Adoption](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Migrating from the Hive metastore to Unity Catalog is a phased project — assess, set up governance, upgrade tables (SYNC or clone), re-create permissions, update code and compute, then cut over and retire legacy paths.

### 1. The big picture
Most organisations adopting UC already have years of tables, jobs and mounts in workspace-level Hive metastores. A big-bang switch is risky; a phased approach lets teams migrate by domain while both worlds coexist. The aim isn't only moving metadata but replacing the old security model (cluster credentials, mounts, table ACLs) with UC's.

### 2. Core concepts and vocabulary
- **Upgrade assessment** — inventory of tables, formats, locations, jobs, mounts, permissions.
- **`SYNC`** — upgrades external Delta/Parquet-style tables (and schemas) into UC without moving data.
- **`DEEP CLONE` / CTAS** — copies managed HMS tables into UC managed tables.
- **Upgrade wizard (UI)** — guided bulk upgrade.
- **Hive federation** — expose an HMS in UC read-only to ease transition.
- **Dual-run period** — both `hive_metastore.*` and UC objects exist.
- **Cutover** — switch jobs/queries to three-level names and retire legacy access.
- **Mounts → external locations/volumes** — storage governance migration.
- **Cluster mode upgrade** — move to UC-compatible access modes/runtimes.
- **Compatibility issues** — unsupported libraries, init scripts, DBFS root usage, RDD code.

### 3. How it works, step by step
1. **Assess**: list tables (managed vs external), formats (non-Delta needs conversion), mounts, jobs, notebooks, secrets, permissions, clusters. Identify blockers.
2. **Foundation**: create the metastore, attach workspaces, set up identities (SCIM, account groups), storage credentials and external locations, catalog layout.
3. **Upgrade tables**: `SYNC` for external tables; `DEEP CLONE`/CTAS for managed; convert Parquet to Delta where needed. Preserve `hive_metastore` originals until validated.
4. **Permissions**: map old ACLs/IAM roles to UC grants for groups; verify with test users.
5. **Code and compute**: replace `schema.table` and `/mnt` paths, move to UC access modes/serverless, update job definitions.
6. **Validate**: row counts, checksums, query results, performance, downstream tools.
7. **Cutover and cleanup**: disable writes to HMS tables, redirect jobs, remove mounts/instance profiles, lock down legacy catalog, decommission.

### 4. Worked example
```sql
-- 1. dry run
SYNC SCHEMA main.sales FROM hive_metastore.sales DRY RUN;

-- 2. upgrade external tables in place
SYNC SCHEMA main.sales FROM hive_metastore.sales;

-- 3. copy a managed table
CREATE TABLE main.sales.customers DEEP CLONE hive_metastore.sales.customers;

-- 4. validate
SELECT (SELECT count(*) FROM hive_metastore.sales.orders) AS old_cnt,
       (SELECT count(*) FROM main.sales.orders)           AS new_cnt;

-- 5. permissions
GRANT USE SCHEMA, SELECT ON SCHEMA main.sales TO `sales-analysts`;
```
Code change: `spark.table("sales.orders")` → `spark.table("main.sales.orders")`; `/mnt/raw/x` → `/Volumes/main/landing/raw/x`. After validation, set `hive_metastore` tables read-only or drop them and remove mounts.

### 5. Under the hood
`SYNC` registers the same storage path in UC; because both metastores then point at the same files, writing through both can conflict, so freeze HMS writers soon after sync (re-run `SYNC` to refresh metadata for schema changes). `DEEP CLONE` copies data and logs into UC-managed storage; incremental re-clone can catch up before cutover. Managed HMS tables on the DBFS root cannot be synced and must be copied.

### 6. Performance and design implications
- Migrate in waves by domain; start with a low-risk domain to learn.
- Run old and new pipelines in parallel and compare outputs before cutover.
- Use clones with incremental refresh to minimise downtime for large tables.
- Update monitoring and cost tags during migration.
- Budget for compute and test effort — it's mostly people work.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SYNC … DRY RUN` | preview upgrade | assessment |
| `SYNC TABLE/SCHEMA` | upgrade external tables | in-place |
| `DEEP CLONE` / CTAS | copy managed | DBFS-root, managed |
| `CONVERT TO DELTA` | Parquet → Delta | non-Delta tables |
| Upgrade wizard | UI bulk | many objects |
| HMS federation | read legacy HMS in UC | gradual transition |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| SYNC in place — external tables, fast | Tables on DBFS root or with unsupported layout |
| Clone — managed tables, want clean UC storage | Huge tables with tight windows (use incremental) |
| Phased by domain | Strong cross-domain dependencies (migrate together) |

### 9. Common mistakes
- Skipping assessment → surprises with mounts and libraries.
- Leaving writers on both metastores → conflicting writes → single writer.
- Migrating tables but not permissions → access gaps or over-exposure.
- Keeping mounts alive → bypass → remove after cutover.
- No rollback plan → keep HMS originals until validated.

### 10. 🎯 Interview kit
**30-second answer:** Assess and prepare UC foundations first, then upgrade external tables with SYNC and managed ones with clone/CTAS, recreate permissions as group grants, update code and compute, validate in parallel, then cut over and remove mounts and legacy access.

**Structure a longer answer:** assessment → foundation → upgrade → permissions → code/compute → validation → cutover → cleanup.

**Likely follow-ups:** *SYNC vs clone?* *Minimise downtime?* *What breaks?*

**Signals interviewers look for:** phased, risk-aware plan.

### 11. Check yourself
- [ ] Draft a wave plan for three domains.
- [ ] Choose SYNC or clone for four tables.
- [ ] List validation checks before cutover.
- [ ] Identify code changes required.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › HMS Federation
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Automatic Enablement of Unity Catalog
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Migrating from HMS to Unity Catalog
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Supported HMS Variants
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › External HMS
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Table migration
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Chapter 11. Accelerating Unity Catalog Adoption
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Fallback mode
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › UCX
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Default Metastore

