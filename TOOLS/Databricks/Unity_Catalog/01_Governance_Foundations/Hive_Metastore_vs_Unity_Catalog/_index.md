---
id: "TOOLS/Databricks/Unity_Catalog/01_Governance_Foundations/Hive_Metastore_vs_Unity_Catalog"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Hive Metastore versus Unity Catalog

**L4 Advanced** · [↑ Governance and Unity Catalog Foundations](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** The legacy Hive metastore is workspace-scoped with weak, file-level security; Unity Catalog is an account-level metastore with a three-level namespace, centralized privileges, lineage and audit.

### 1. The big picture
Each Databricks workspace historically had its own Hive metastore: tables registered per workspace, access controlled with table ACLs or cloud storage permissions, and no shared view across workspaces. Unity Catalog (UC) replaced this with one governance layer across all workspaces in an account. Most migration work is moving `hive_metastore` tables into UC.

### 2. Core concepts and vocabulary
- **Hive metastore (HMS)** — per-workspace metadata store (`hive_metastore` catalog), two-level `schema.table`.
- **Unity Catalog metastore** — account-level, regional; attached to many workspaces.
- **Three-level namespace** — `catalog.schema.table`.
- **Table ACLs** — legacy privileges in HMS (only on certain cluster modes).
- **Storage credential / external location** — UC objects governing cloud paths.
- **`SYNC`** — command to upgrade external HMS tables into UC.
- **Federation (HMS federation)** — expose an external HMS/Glue in UC read-only.
- **`hive_metastore` catalog in UC workspaces** — legacy tables still reachable.

### 3. How it works, step by step
**HMS:** a cluster resolves `schema.table` from the workspace metastore, then reads files with the cluster's cloud credentials (instance profile / mounted storage). Permissions rely on cluster-level access or table ACLs.

**UC:** the engine resolves `catalog.schema.table` in the account metastore, checks the user's privileges, requests a short-lived credential for the table's storage from UC and reads the data. Every access is logged and lineage recorded.

| Feature | Hive metastore | Unity Catalog |
|---|---|---|
| Scope | one workspace | account, many workspaces |
| Namespace | schema.table | catalog.schema.table |
| Security | table ACLs / cloud IAM | centralized grants, row/column security |
| Credentials | cluster-wide | per-access, scoped, short-lived |
| Lineage / audit | limited | built-in, column-level |
| Objects | tables, views | + volumes, models, functions, connections |
| Sharing | none native | Delta Sharing |
| Compute support | any | UC-enabled modes |

### 4. Worked example
```sql
-- legacy
SELECT * FROM hive_metastore.sales.orders;

-- upgrade an external table to UC without copying data
SYNC TABLE main.sales.orders FROM hive_metastore.sales.orders;

-- upgrade a managed HMS table (copies via DEEP CLONE or CTAS)
CREATE TABLE main.sales.customers DEEP CLONE hive_metastore.sales.customers;

SELECT * FROM main.sales.orders;
```
Reading it: `SYNC` registers the same files under a UC name (external tables only); managed HMS tables need a copy. After migration, privileges are re-created in UC and jobs are updated to three-level names.

### 5. Under the hood
HMS stores table definitions in a relational database and relies on the storage layer for security — anyone with the cluster's credentials can read the files, bypassing table rules. UC inverts this: storage access is brokered, so compute never holds broad permanent credentials. Because UC is account-scoped, a table registered once is visible and governable in every attached workspace.

### 6. Performance and design implications
- Migrating can improve security without changing query performance; UC adds small metadata overhead.
- Dual-running (HMS + UC) causes naming confusion — use clear catalog naming and a cutover plan.
- Mounts and instance-profile access must be replaced by external locations/volumes.
- Some legacy cluster modes and libraries cannot use UC; plan compute upgrades.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SYNC TABLE/SCHEMA` | upgrade external tables | migration |
| `DEEP CLONE` / CTAS | copy managed tables | migration |
| `SHOW CATALOGS` | list catalogs incl. `hive_metastore` | orientation |
| Upgrade wizard | UI-assisted upgrade | bulk moves |
| HMS federation | read external HMS in UC | gradual migration |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| UC for all new work | Region/cloud features not yet supported (check) |
| `SYNC` for external tables | Tables written by external systems with changing paths |
| Federation as stepping stone | You need write access through UC to HMS tables |

### 9. Common mistakes
- Assuming table ACLs protect files → direct path access bypasses → move to UC.
- Migrating tables but not jobs → broken references → update to three-level names.
- Leaving mounts in place → ungoverned path access → external locations.
- `SYNC` on managed tables → unsupported → clone instead.
- Not inventorying privileges → access gaps after cutover.

### 10. 🎯 Interview kit
**30-second answer:** HMS is per-workspace, two-level and relies on storage credentials for security. UC is account-wide, three-level, with centralized privileges, scoped credentials, lineage and audit, and also governs volumes, models and sharing.

**Structure a longer answer:** limitations of HMS → UC model → migration steps (inventory, SYNC/clone, permissions, jobs) → pitfalls.

**Likely follow-ups:** *Why was HMS insecure?* *What does SYNC do?* *External vs managed migration?*

**Signals interviewers look for:** security model difference.

### 11. Check yourself
- [ ] Contrast five HMS and UC features.
- [ ] Migrate one external and one managed table.
- [ ] Explain why file access bypassed HMS ACLs.
- [ ] List steps for a workspace cutover.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Accessing the Hive Metastore
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Why the Metastore Matters
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data Catalogs › Unified Data Catalog
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Managing Data Security in the Hive Metastore
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Running the Hive Metastore
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Definition: Apache Hive
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › BROWSE Privilege
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Limitations
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Instance Profile
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Apache Sentry

