---
id: "TOOLS/Databricks/Unity_Catalog/05_AI_Compliance_and_Adoption/Compliance_and_GDPR"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Compliance, GDPR and Data Contracts

**L4 Advanced** · [↑ AI Governance, Compliance and Adoption](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Compliance with regulations like GDPR on Databricks means classifying personal data, restricting and auditing access, honouring deletion and retention obligations (including Delta's time-travel files), and being able to prove it.

### 1. The big picture
Regulations (GDPR, CCPA, HIPAA, SOC 2, PCI) turn into technical requirements: know where personal data lives, limit who sees it, keep it only as long as needed, delete on request, and show evidence. A lakehouse complicates this because data is copied across layers and Delta keeps old versions — so deletion and retention need deliberate design.

### 2. Core concepts and vocabulary
- **Personal data / PII** — information relating to an identifiable person.
- **Data subject rights** — access, rectification, erasure ("right to be forgotten"), portability.
- **Lawful basis / purpose limitation / minimisation** — processing principles.
- **Data residency** — data must stay in a region/jurisdiction.
- **Pseudonymisation / anonymisation** — replacing identifiers (hash, token) vs irreversibly removing identifiability.
- **Retention policy** — how long data is kept.
- **Row filters / column masks** — restricted views of PII.
- **Audit trail** — evidence of access and changes.
- **Delta deletion mechanics** — `DELETE` is logical until `VACUUM`; deletion vectors, time travel.
- **DPIA / records of processing** — documentation obligations.

### 3. How it works, step by step
1. **Inventory and classify**: tag PII columns (`classification=pii`), record owner and purpose per dataset; use lineage to find derived copies.
2. **Minimise**: don't ingest unneeded fields; pseudonymise early (silver) and keep the mapping table tightly restricted.
3. **Restrict**: grants to groups, column masks, row filters, workspace binding, region-bound catalogs for residency.
4. **Retain**: define retention per table; implement with scheduled deletes plus `VACUUM` after the time-travel window.
5. **Erase on request**: find the subject via keys, `DELETE` across all tables (use lineage), then `OPTIMIZE`/`VACUUM` so old files are physically removed within your stated SLA; handle backups and downstream shares.
6. **Evidence**: audit logs, lineage, access reviews, documented processes.

### 4. Worked example
```sql
-- classify + mask
ALTER TABLE prod.crm.customers ALTER COLUMN email SET TAGS ('classification' = 'pii');
ALTER TABLE prod.crm.customers ALTER COLUMN email SET MASK prod.sec.mask_email;

-- erasure request for customer 42 across tables found via lineage
DELETE FROM prod.silver.customers WHERE customer_id = 42;
DELETE FROM prod.gold.customer_profiles WHERE customer_id = 42;

-- make deletion physical after the retention window (or shorten it for these tables)
ALTER TABLE prod.silver.customers SET TBLPROPERTIES (delta.deletedFileRetentionDuration = 'interval 7 days');
VACUUM prod.silver.customers;

-- find PII columns
SELECT table_name, column_name FROM prod.information_schema.column_tags
WHERE tag_name = 'classification' AND tag_value = 'pii';
```
Reading it: logical deletes happen immediately; physical removal occurs after `VACUUM` once the retention period has passed, so the erasure SLA (e.g. 30 days) must account for retention settings. Downstream shares, caches, ML training sets and backups also need handling.

### 5. Under the hood
Delta rewrites files on `DELETE` (or marks rows with deletion vectors), leaving the old files for time travel until `VACUUM`. With deletion vectors, `REORG TABLE … APPLY (PURGE)` rewrites files to physically drop deleted rows. Streaming checkpoints, change data feed files and downstream materialisations may also hold the data. Audit logs show access events for evidence; masks and filters are evaluated at query time.

### 6. Performance and design implications
- Keep PII in few well-governed tables; reference by surrogate key elsewhere (easier erasure).
- Short retention on PII tables vs long retention elsewhere may be justified.
- Frequent small `DELETE`s on huge tables are costly — batch erasure requests.
- Region-bound metastores and catalogs satisfy residency; avoid cross-region sharing of personal data.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SET TAGS`, `information_schema.*_tags` | classify and find PII | inventory |
| Column mask / row filter | restrict visibility | sensitive columns |
| `DELETE` + `VACUUM` / `REORG … PURGE` | physical erasure | data subject requests |
| `delta.deletedFileRetentionDuration` | control time-travel window | retention design |
| `system.access.audit` | evidence | audits |
| Region-bound catalogs, workspace binding | residency | regulated data |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Pseudonymise early with a restricted key table | You need raw identifiers broadly (rethink purpose) |
| Short retention on PII tables | Business needs long audit history (separate non-PII history) |
| Central erasure workflow | Ad-hoc manual deletes across teams |

### 9. Common mistakes
- Believing `DELETE` erases data → files remain until VACUUM → purge workflow.
- Copies of PII in dev/test/exports → untracked → lineage and masked copies.
- Forgetting CDF files, checkpoints, ML datasets, shares → residual data.
- No evidence trail → can't prove compliance → keep audit and process records.
- Cross-region replication ignoring residency.

### 10. 🎯 Interview kit
**30-second answer:** Classify PII with tags, restrict it using grants, masks and region-bound catalogs, minimise and pseudonymise early, set retention, and implement erasure as DELETE plus VACUUM/PURGE across all derived copies found via lineage, with audit logs as evidence.

**Structure a longer answer:** inventory → protect → retain → erase → prove.

**Likely follow-ups:** *Why isn't DELETE enough?* *Handle time travel and backups?* *Data residency?*

**Signals interviewers look for:** understanding Delta's retention vs erasure.

### 11. Check yourself
- [ ] Describe an end-to-end erasure workflow.
- [ ] Find all PII columns with tags.
- [ ] Explain how time travel affects compliance.
- [ ] Design residency controls for EU data.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › Chapter 10. Being Compliant with Regulatory Standards
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › GDPR Compliance
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › Simplifying the Compliance Journey on Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › Data Contracts
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › The Platform Decision
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Ensuring Compliance with Data Protection Regulations
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › Detecting and Securing Sensitive Data
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Data Products and Their Relationship to Data Assets
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Data consumption and delivery
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Data classification

