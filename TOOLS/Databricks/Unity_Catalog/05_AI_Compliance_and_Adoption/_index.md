---
id: "TOOLS/Databricks/Unity_Catalog/05_AI_Compliance_and_Adoption"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# AI Governance, Compliance and Adoption

**L3 Practitioner** · [↑ Unity Catalog](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** AI, compliance and adoption addresses the long-term side of Unity Catalog: governing AI assets, meeting regulatory obligations like GDPR, and migrating legacy Hive metastore estates onto the governed platform.

### 1. The big picture
Once UC is in place, three questions follow: how do we govern models and generative AI, how do we prove regulatory compliance, and how do we bring everything legacy under the same umbrella? This section answers each and shows how they depend on the foundations (hierarchy, grants, lineage, audit).

### 2. Core concepts and vocabulary
- **AI governance** — privileges, lineage, gateways and logging for AI assets.
- **Compliance** — classification, minimisation, retention, erasure, evidence.
- **Migration** — HMS → UC via assessment, SYNC/clone, permissions, cutover.

### 3. How it works, step by step
1. Migrate legacy assets so everything sits under UC.
2. Classify data and apply protections and retention.
3. Register and govern models and endpoints with the same privileges and lineage.
4. Monitor with system tables; produce audit evidence.

| Topic | Lesson |
|---|---|
| Models, endpoints, LLM access | AI Governance |
| Regulations, erasure, residency | Compliance and GDPR |
| Legacy estate | Migrating from HMS |

### 4. Worked example
A retailer migrates its Hive tables domain by domain, tags PII columns, masks emails for analysts, registers a churn model in UC with an approval alias, routes LLM calls through an AI Gateway with logging, and runs an erasure workflow that deletes customer records across tables and vacuums them within 30 days.

### 5. Under the hood
All three areas reuse the same engine-level controls: authorisation checks, lineage graph, audit events and managed storage. That is why migration precedes everything — assets outside UC lack these guarantees.

### 6. Performance and design implications
Sequence the work: foundations and migration first, classification and controls next, AI governance and compliance reporting after. Automate with IaC and scheduled checks.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SYNC`, `DEEP CLONE` | migrate | adoption |
| Tags, masks, `VACUUM` | compliance | PII handling |
| Model privileges, AI Gateway | AI control | production AI |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Migrate first, govern after | Urgent compliance need (prioritise regulated data first) |
| Central AI gateway | Single low-risk model |

### 9. Common mistakes
- Governing AI separately from data.
- Treating DELETE as erasure.
- Leaving legacy mounts after migration.

### 10. 🎯 Interview kit
**30-second answer:** Move legacy assets into UC, then apply classification, retention and erasure workflows for compliance, and extend privileges, lineage and gateway controls to models and LLM endpoints so one governance plane covers data and AI.

**Structure a longer answer:** migrate → protect → govern AI → prove compliance.

**Likely follow-ups:** *Where do you start?* *How do you evidence compliance?*

**Signals interviewers look for:** sequencing and unified governance.

### 11. Check yourself
- [ ] Sequence migration, compliance and AI governance work.
- [ ] Name evidence sources for an audit.
- [ ] Explain why unmigrated assets weaken governance.
<!-- explainer:end -->

## In this section (study in order)

1. [Governing AI and ML Assets](<AI_Governance/_index.md>) (L4 Advanced)
2. [Compliance, GDPR and Data Contracts](<Compliance_and_GDPR/_index.md>) (L4 Advanced)
3. [Adopting Unity Catalog and Migrating from HMS](<Migrating_from_HMS/_index.md>) (L4 Advanced)

## References

- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Compliance and Regulations
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › What Is AI Governance?
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Chapter 11. Accelerating Unity Catalog Adoption
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Complying with Increasing Regulations

