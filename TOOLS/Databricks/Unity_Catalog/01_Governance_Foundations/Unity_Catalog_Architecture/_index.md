---
id: "TOOLS/Databricks/Unity_Catalog/01_Governance_Foundations/Unity_Catalog_Architecture"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Unity Catalog Architecture and Object Model

**L4 Advanced** · [↑ Governance and Unity Catalog Foundations](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog is an account-level metastore holding a hierarchy of securable objects (metastore → catalog → schema → table/view/volume/function/model) with privileges, credentials, lineage and audit enforced for every compute attached to it.

### 1. The big picture
UC is the governance control plane of Databricks. One metastore per region serves many workspaces; objects are organised hierarchically so privileges and storage locations can be set at coarse levels and inherited. Understanding the object model is the foundation for every other UC topic.

### 2. Core concepts and vocabulary
- **Account** — top-level Databricks entity owning users, groups, workspaces and metastores.
- **Metastore** — regional UC instance; has a default storage root (optional); attached to workspaces.
- **Catalog** — top-level container (environment/domain); can have its own managed storage.
- **Schema (database)** — second level; groups tables, views, volumes, functions, models.
- **Securable object** — anything privileges can be granted on: catalog, schema, table, view, volume, function, model, external location, storage credential, connection, share, recipient.
- **Principal** — user, group, service principal.
- **Ownership** — each object has an owner with full control.
- **Managed storage location** — where managed tables/volumes are stored (metastore, catalog or schema level).
- **Information schema / system tables** — metadata and operational data exposed via SQL.

### 3. How it works, step by step
1. Account admin creates a metastore in a region and assigns it to workspaces.
2. Admins create catalogs (optionally with `MANAGED LOCATION`), schemas and objects.
3. Privileges are granted to groups on securables; lower levels inherit from higher ones.
4. A query from any attached workspace is sent with the user identity; UC authenticates, authorises, resolves object → storage path.
5. UC vends a temporary credential for that path to the compute; data is read directly from storage.
6. The request is logged to the audit log and lineage is recorded.

```
Account
 └─ Metastore (region)
     ├─ Storage credential ─ External location
     ├─ Catalog
     │   └─ Schema
     │       ├─ Table / View / Materialized view
     │       ├─ Volume
     │       ├─ Function
     │       └─ Registered model
     ├─ Share / Recipient (Delta Sharing)
     └─ Connection (Lakehouse Federation)
```

### 4. Worked example
```sql
CREATE CATALOG finance MANAGED LOCATION 'abfss://uc@acct.dfs.core.windows.net/finance';
CREATE SCHEMA  finance.reporting;
CREATE TABLE   finance.reporting.revenue (day DATE, amount DECIMAL(14,2));

GRANT USE CATALOG ON CATALOG finance TO `analysts`;
GRANT USE SCHEMA, SELECT ON SCHEMA finance.reporting TO `analysts`;

SELECT current_metastore(), current_catalog();
SELECT * FROM finance.information_schema.tables;
```
Reading it: `analysts` can use the catalog and select from any table in the schema — including tables created later, thanks to inheritance. Data lands under the catalog's managed location, separate from other catalogs.

### 5. Under the hood
The metastore service stores metadata and policy in a managed database and exposes APIs used by Databricks compute and, via open APIs, external engines. Access to the underlying cloud storage is brokered: UC holds or references cloud identities (storage credentials) and issues short-lived, path-scoped tokens at query time. Managed tables live in UC-controlled paths with generated directory names, so users shouldn't access them by path. Lineage and audit events are emitted from the engine and surfaced in system tables.

### 6. Performance and design implications
- One metastore per region; place workspaces and storage in that region.
- Use catalogs to separate environments (dev/test/prod) or domains with their own storage and owners.
- Prefer privileges at catalog/schema level to avoid per-table grant sprawl.
- Metadata calls are cached; cross-region access incurs latency and egress.
- Plan naming standards early (e.g. `domain_env`).

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE CATALOG … MANAGED LOCATION` | isolate storage | domains, environments |
| `GRANT/REVOKE` | privileges | access |
| `SHOW GRANTS ON …` | inspect | audits |
| `information_schema` | metadata queries | discovery |
| `system.*` schemas | operational data | audit, billing, lineage |
| `ALTER … OWNER TO` | change owner | handover |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Catalog per environment | Tiny team where one catalog suffices |
| Catalog per domain with own storage | Cross-domain joins need frequent sharing (still works, plan grants) |
| Metastore-level storage root | Strict isolation of storage per catalog is required |

### 9. Common mistakes
- Granting on individual tables → sprawl → schema/catalog-level grants to groups.
- Forgetting `USE CATALOG`/`USE SCHEMA` → "not found" errors → grant traversal privileges.
- Accessing managed table paths directly → unsupported and unsafe → use table names.
- Multiple metastores in one region by accident → fragmented governance → one per region.
- Owner set to a departing user → orphaned control → owners as groups.

### 10. 🎯 Interview kit
**30-second answer:** Unity Catalog has one metastore per region, shared by workspaces, with catalog → schema → object hierarchy. Privileges inherit downward, storage access is brokered via credentials, and lineage and audit are automatic.

**Structure a longer answer:** hierarchy → securables → access flow with credential vending → storage layout → design patterns.

**Likely follow-ups:** *Where do managed tables live?* *What does USE CATALOG do?* *Cross-region?*

**Signals interviewers look for:** accurate object model and inheritance.

### 11. Check yourself
- [ ] Draw the object hierarchy.
- [ ] Explain credential vending in a query.
- [ ] Set up a catalog with isolated storage and grants.
- [ ] Describe inheritance of privileges.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Unity Catalog Access Controls
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Unity Catalog Architecture
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Unity Catalog Architecture
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Metastore Admin
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Data Object Hierarchy
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › UC Three-Level Namespace
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › The metastore regional construct
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Catalog Layout and Nomenclature
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Managing data catalogs
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Access Management

