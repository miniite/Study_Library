---
id: "TOOLS/Databricks/Unity_Catalog/01_Governance_Foundations/Data_Governance_Concepts"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Data Governance Concepts and the Governance Stack

**L4 Advanced** · [↑ Governance and Unity Catalog Foundations](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Data governance is the set of policies, roles and controls that make data discoverable, secure, compliant and trustworthy — Unity Catalog is where Databricks implements them.

### 1. The big picture
Without governance a lakehouse becomes a swamp: nobody knows what data exists, who may use it, where it came from, or whether it is correct. Governance answers four questions — *who can access what*, *what is it and who owns it*, *where did it come from*, and *is it fit for use* — and must be enforced technically, not just documented.

### 2. Core concepts and vocabulary
- **Data governance** — people, process and technology managing data availability, usability, integrity and security.
- **Data steward / owner** — accountable person for a dataset's definition and access decisions.
- **Access control** — authentication (who you are) plus authorization (what you may do); least privilege.
- **Data classification** — labels such as public, internal, confidential, PII.
- **Lineage** — upstream/downstream trace of data flows.
- **Data catalog / discovery** — searchable inventory with metadata and tags.
- **Auditing** — recorded evidence of access and changes.
- **Data quality** — accuracy, completeness, timeliness, consistency.
- **Compliance** — adherence to GDPR, HIPAA, SOC 2 and internal policy.
- **Centralized vs federated governance** — one team decides vs domains own their data under shared standards (data mesh).

### 3. How it works, step by step
1. Define ownership: assign owners for domains and datasets.
2. Classify data and tag sensitive columns.
3. Define policies: who (groups) gets which privileges on which objects.
4. Enforce centrally in the platform: grants, row filters, column masks.
5. Record: audit logs and lineage are captured automatically.
6. Monitor quality and access patterns; review periodically.
7. Respond to requests: access approvals, deletion (GDPR), incident investigations.

| Pillar | Question | Unity Catalog feature |
|---|---|---|
| Access | Who can do what? | grants, groups, row/column security |
| Discovery | What exists? | catalog explorer, tags, search |
| Lineage | Where from? | column-level lineage |
| Audit | Who did what? | system tables, audit logs |
| Quality | Is it right? | constraints, expectations, monitoring |
| Sharing | Who outside may see it? | Delta Sharing |

### 4. Worked example
```sql
-- classify and protect
ALTER TABLE prod.hr.employees ALTER COLUMN ssn SET TAGS ('classification' = 'pii');
GRANT SELECT ON TABLE prod.hr.employees TO `hr-analysts`;
ALTER TABLE prod.hr.employees ALTER COLUMN ssn SET MASK prod.hr.mask_ssn;

-- who accessed it?
SELECT event_time, user_identity.email, action_name
FROM system.access.audit
WHERE request_params.full_name_arg = 'prod.hr.employees'
ORDER BY event_time DESC;
```
Reading it: the SSN is tagged and masked for non-privileged users, access is group-based, and the audit table answers "who touched this?" — the three controls a compliance review asks for.

### 5. Under the hood
Technical governance is enforced at the engine level: when a query runs, Unity Catalog checks privileges, applies filters/masks, vends scoped storage credentials and logs the event. Policy is metadata stored centrally, so every workspace and compute type sees the same rules. Lineage is derived from query plans at runtime, not manually declared.

### 6. Performance and design implications
- Grant to groups, never individuals, to keep policy manageable.
- Centralize standards (naming, tags, retention) but delegate ownership to domains.
- Row filters and masks add per-query overhead; apply to sensitive columns only.
- Governance cost is mostly process: owners, reviews and automation.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `GRANT/REVOKE` | privileges | access policy |
| `SET TAGS` | classification | PII, domain |
| Row filter / column mask | fine-grained security | sensitive data |
| `system.access.audit` | audit queries | reviews, incidents |
| Lineage views | impact analysis | change planning |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Centralized governance — small org, strict regulation | Many autonomous domains (bottleneck) |
| Federated — large org, domain expertise | No shared standards (inconsistency) |
| Fine-grained security | Performance-critical paths with no sensitive data |

### 9. Common mistakes
- Governance as documents only → unenforced → implement in the platform.
- Granting to individuals → drift and orphaned access → groups.
- No owners → nobody approves/answers → assign stewards.
- Ignoring lineage → surprise breakages → use lineage in change reviews.
- Over-restricting → shadow copies → make approved access easy.

### 10. 🎯 Interview kit
**30-second answer:** Governance means controlling and documenting who can access what data, what it means, where it came from and whether it is trustworthy. In Databricks, Unity Catalog centralises access control, tagging, lineage and audit across workspaces.

**Structure a longer answer:** pillars → roles → technical enforcement → compliance example → trade-offs.

**Likely follow-ups:** *Centralized vs federated?* *Least privilege?* *How handle GDPR?*

**Signals interviewers look for:** policy enforced technically, group-based design.

### 11. Check yourself
- [ ] Name six governance pillars and the UC feature for each.
- [ ] Design access for HR data with masking.
- [ ] Explain centralized vs federated models.
- [ ] Use audit data to answer a "who accessed" question.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Chapter 1. The Modern Governance Stack
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Governing the Ungoverned
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › What Is Data Governance and Data Security?
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Data governance and data security
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Importance of Data Governance
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — D
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Data Governance Best Practices
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › The Emergence of Data Governance
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Introduction
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Benefits of Effective Data Governance

