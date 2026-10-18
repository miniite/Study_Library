---
id: "TOOLS/Databricks/Unity_Catalog/01_Governance_Foundations"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Governance and Unity Catalog Foundations

**L3 Practitioner** · [↑ Unity Catalog](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Governance foundations explain why data governance matters, how the legacy Hive metastore fell short, and how Unity Catalog's account-level hierarchy provides the base for access control, lineage and audit.

### 1. The big picture
This section sets the vocabulary and architecture for everything else in Unity Catalog: governance goals (concepts), the problem with workspace-scoped metastores (HMS vs UC), and the new object model (architecture).

### 2. Core concepts and vocabulary
- **Governance pillars** — access, discovery, lineage, audit, quality, sharing.
- **Metastore / catalog / schema / object** — UC hierarchy.
- **Securable, principal, privilege** — what is protected, who, and what they may do.
- **Hive metastore** — legacy per-workspace metastore.
- **Credential vending** — short-lived scoped storage tokens.

### 3. How it works, step by step
1. Decide governance goals and owners.
2. Create the UC metastore, attach workspaces.
3. Build the catalog/schema hierarchy matching domains or environments.
4. Migrate legacy HMS assets.
5. Apply privileges, tags, masks.
6. Verify via audit and lineage.

### 4. Worked example
```sql
SHOW CATALOGS;                        -- hive_metastore (legacy), main, prod ...
SELECT current_metastore();
SHOW GRANTS ON CATALOG prod;
```
Reading it: confirms which governance layer a workspace sees and who has access at the top level.

### 5. Under the hood
Every access flows through the metastore service: authenticate, authorise, resolve storage, vend credential, log. That single choke point is what makes consistent governance possible across notebooks, jobs, SQL warehouses and external engines.

### 6. Performance and design implications
Design the hierarchy first; changing catalog structure later is disruptive. Use groups for grants and automate with Terraform or SQL scripts.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SHOW CATALOGS` / `SHOW GRANTS` | inspect | orientation |
| `SYNC` | migrate external tables | HMS upgrade |
| `system.access.audit` | audit | review |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| UC for new work | A dependency still requires legacy modes |
| Domain-based catalogs | Org structure is unstable |

### 9. Common mistakes
- Skipping design of the hierarchy → refactors later.
- Mixing HMS and UC naming in jobs.
- Granting to users instead of groups.

### 10. 🎯 Interview kit
**30-second answer:** Governance means controlled, documented, auditable data use. Unity Catalog replaces per-workspace Hive metastores with one account-level metastore and a catalog.schema.object hierarchy, enforcing privileges and capturing lineage and audit centrally.

**Structure a longer answer:** why governance → HMS limits → UC architecture → rollout.

**Likely follow-ups:** *HMS vs UC?* *What does the metastore do per query?*

**Signals interviewers look for:** coherent view across the three child topics.

### 11. Check yourself
- [ ] Summarise governance pillars.
- [ ] Explain why HMS was insufficient.
- [ ] Sketch a UC hierarchy for two domains and three environments.
<!-- explainer:end -->

## In this section (study in order)

1. [Data Governance Concepts and the Governance Stack](<Data_Governance_Concepts/_index.md>) (L4 Advanced)
2. [Hive Metastore versus Unity Catalog](<Hive_Metastore_vs_Unity_Catalog/_index.md>) (L4 Advanced)
3. [Unity Catalog Architecture and Object Model](<Unity_Catalog_Architecture/_index.md>) (L4 Advanced)

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Governing Data with Unity Catalog
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Conclusion
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Leveraging Unity Catalog for Efficient Data Governance and Metadata Management
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Databricks Unity Catalog: Enabling Unified Governance
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — D
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › The Governance Story So Far
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Conclusion
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › The Governance Model of Unity Catalog
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Centralized Governance with Unity Catalog
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data Catalogs › Data Governance and Security

