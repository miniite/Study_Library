---
id: "TOOLS/Databricks/Unity_Catalog/04_Observability_and_Sharing"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Observability, Discovery and Sharing

**L3 Practitioner** · [↑ Unity Catalog](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Observability and sharing is how you see what is happening to governed data (lineage, system tables, quality monitoring) and how you safely extend it outside the metastore (Delta Sharing and open access).

### 1. The big picture
A governed platform must answer "where did this come from, who used it, is it healthy, and who outside can see it?". UC covers each: lineage and discovery, system tables and audit, data quality monitoring, and sharing.

### 2. Core concepts and vocabulary
- **Lineage, tags, comments** — discovery and impact analysis.
- **System tables / audit** — queryable operational record.
- **Constraints, expectations, monitors** — quality controls.
- **Share, recipient** — governed external access.

### 3. How it works, step by step
1. Workloads run on UC compute; lineage and audit events are captured automatically.
2. Stewards enrich assets with tags and comments.
3. Monitors profile critical tables; alerts notify owners.
4. System tables feed dashboards for security, cost and performance.
5. Shares publish curated tables to partners; usage is audited.

| Need | Lesson |
|---|---|
| Find data, assess impact | Lineage and Discovery |
| Evidence and cost | System Tables and Audit |
| Trustworthiness | Data Quality and Monitoring |
| External consumers | Delta Sharing and Open Access |

### 4. Worked example
A column is being deprecated: check `column_lineage` for dependents, notify owners found via tags, confirm via `audit` that no external recipient reads it, deprecate, and watch the quality monitor for null spikes after the change.

### 5. Under the hood
All four capabilities derive from the same engine-level events: query plans produce lineage, request authorisation produces audit, table scans feed monitors, and the sharing server brokers outside reads. They surface as tables, which means they can be governed and joined like any other data.

### 6. Performance and design implications
Always filter system tables by date; monitor only critical assets; share curated data; archive audit data if you need over a year.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `system.access.*` | lineage and audit | investigations |
| Quality monitors, alerts | detect issues | critical tables |
| `CREATE SHARE` | publish | partners |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Built-in observability | Need a central SIEM (export logs) |
| Sharing instead of copies | Recipient needs write access |

### 9. Common mistakes
- Unfiltered system-table scans.
- Sharing raw sensitive data.
- Monitoring without owners.

### 10. 🎯 Interview kit
**30-second answer:** UC captures lineage and audit automatically, exposes them via system tables, adds quality monitoring with alerts, and shares governed data externally through Delta Sharing without copying.

**Structure a longer answer:** visibility → evidence → trust → external access → example.

**Likely follow-ups:** *How do you assess impact of a change?* *How prove who accessed data?*

**Signals interviewers look for:** using tooling to answer real governance questions.

### 11. Check yourself
- [ ] Answer "who used this table and what depends on it?"
- [ ] Explain how quality issues are detected and routed.
- [ ] Decide between sharing and giving workspace access.
<!-- explainer:end -->

## In this section (study in order)

1. [System Tables and Audit Logs](<System_Tables_and_Audit/_index.md>) (L4 Advanced)
2. [Lineage and Data Discovery](<Lineage_and_Discovery/_index.md>) (L4 Advanced)
3. [Data Quality and Lakehouse Monitoring](<Data_Quality_and_Monitoring/_index.md>) (L4 Advanced)
4. [Delta Sharing, Open Access and OSS Unity Catalog](<Delta_Sharing_and_Open_Access/_index.md>) (L4 Advanced)

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Lineage Observability
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Conclusion
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Identifying unused objects
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Compute Observability
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — I › J
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Query History and Storage Observability
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Chapter 7. Observability and Discoverability
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Data Sharing and Collaboration › Chapter 8. Data Sharing and Collaboration
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Q › S
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Cost Observability

