---
id: "TOOLS/Databricks/Unity_Catalog/04_Observability_and_Sharing/Lineage_and_Discovery"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Lineage and Data Discovery

**L4 Advanced** · [↑ Observability, Discovery and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog automatically captures table- and column-level lineage from executed queries and exposes it, with tags, comments and search, so people can find data and know what depends on it.

### 1. The big picture
Two daily questions: "where is the data I need?" (discovery) and "what breaks if I change this?" (impact analysis). Manual documentation goes stale; UC derives lineage from actual workloads and lets stewards enrich assets with metadata, giving an always-current map.

### 2. Core concepts and vocabulary
- **Lineage** — directed graph of how data flows between tables, views, columns, notebooks, jobs, dashboards, models.
- **Column-level lineage** — which source columns feed a target column.
- **Upstream / downstream** — sources vs consumers.
- **Catalog Explorer** — UI to browse, search, view lineage and insights.
- **Tags** — key/value labels (`pii`, `domain=sales`) on catalogs, schemas, tables, columns.
- **Comments / descriptions** — documentation, including AI-generated suggestions.
- **Governed tags / certification** — marking trusted ("certified") assets.
- **Popularity / usage insights** — who queries what.
- **Lineage system tables** — `system.access.table_lineage`, `column_lineage`.
- **External lineage** — metadata describing flows from/to non-Databricks systems.

### 3. How it works, step by step
1. Users and jobs run SQL, DataFrame code, DLT pipelines or ML training on UC-enabled compute.
2. The engine analyses each query plan and emits lineage events (source → target, with columns).
3. Events are stored for about a year and visible in Catalog Explorer and system tables, filtered by the viewer's privileges.
4. Stewards add comments and tags; search indexes names, comments and tags.
5. Users search, open an asset, view sample data, lineage graph and usage.
6. Before changes, engineers inspect downstream dependents.

### 4. Worked example
```sql
COMMENT ON TABLE prod.sales.orders IS 'One row per order; source: ERP, refreshed hourly';
ALTER TABLE prod.sales.orders ALTER COLUMN email SET TAGS ('classification' = 'pii');

-- impact analysis: who reads orders?
SELECT DISTINCT target_table_full_name, entity_type
FROM system.access.table_lineage
WHERE source_table_full_name = 'prod.sales.orders'
  AND event_time > current_date() - 30;

-- column-level
SELECT source_column_name, target_table_full_name, target_column_name
FROM system.access.column_lineage
WHERE source_table_full_name = 'prod.sales.orders';
```
Reading it: the first query lists downstream tables, notebooks, dashboards; the second shows exactly which target columns depend on source columns, e.g. when deprecating a column.

### 5. Under the hood
Lineage is computed at runtime from logical plans, so it reflects what actually executed, not what was intended; code that never runs leaves no lineage. It covers Spark SQL/DataFrame operations on UC objects; operations through unsupported paths (e.g. raw file copies outside UC) may be missing. Visibility respects permissions: you see only nodes you can access.

### 6. Performance and design implications
- No query overhead for users; storage is managed by Databricks.
- Quality of discovery depends on documentation: enforce comments and tags via process/automation.
- Use tags consistently (controlled vocabulary).
- Combine lineage with data quality to trace bad data to origin.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `COMMENT ON` | document | all assets |
| `SET TAGS` | classify/organise | PII, domain, certification |
| Catalog Explorer lineage tab | visual graph | impact analysis |
| `system.access.table_lineage` / `column_lineage` | programmatic lineage | automation |
| Search / filter by tag | discovery | finding data |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Rely on automatic lineage | Flows happen outside UC-governed compute |
| Enforce tags by policy | Free-text tags create chaos |
| AI-generated comments | Descriptions need domain accuracy (review) |

### 9. Common mistakes
- Assuming lineage is complete for non-UC flows → gaps → document external flows.
- Undocumented tables → poor discovery → comment standards.
- Inconsistent tags → search noise → controlled vocabulary.
- Ignoring lineage in change reviews → surprise breakage.
- Forgetting lineage is permission-filtered.

### 10. 🎯 Interview kit
**30-second answer:** UC records lineage automatically from executed queries, down to column level, and stores it for viewing in Catalog Explorer and system tables. Combined with comments, tags and search it supports discovery, impact analysis and compliance.

**Structure a longer answer:** why → how captured → how used (discovery, impact) → limits → enrichment practices.

**Likely follow-ups:** *Column lineage use?* *Retention?* *External systems?*

**Signals interviewers look for:** practical use cases.

### 11. Check yourself
- [ ] Find downstream consumers of a table.
- [ ] Tag a PII column and find all PII columns.
- [ ] List lineage limitations.
- [ ] Plan a column deprecation using lineage.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Lineage
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data Catalogs › Data Lineage
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Understanding data flow
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Data Lineage
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › What Is Data Discovery?
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Data Sharing and Collaboration › Cross-metastore data discovery and lineage
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › First and Last Mile Lineage
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Lineage Across Data and AI assets
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — D
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Data application or workflow lineage

