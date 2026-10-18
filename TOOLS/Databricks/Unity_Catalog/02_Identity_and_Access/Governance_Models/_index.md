---
id: "TOOLS/Databricks/Unity_Catalog/02_Identity_and_Access/Governance_Models"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Governance Models and Admin Roles

**L4 Advanced** · [↑ Identity and Access Control](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** How you lay out catalogs, schemas, owners and admins — centrally controlled, domain-federated, or a hybrid — determines how governance scales in Unity Catalog.

### 1. The big picture
UC gives the mechanisms (hierarchy, grants, ownership); the *governance model* is the organisational pattern on top. A small company may let a central platform team own everything; a large one delegates catalogs to domains while enforcing shared standards. The right pattern balances control, speed and clarity of accountability.

### 2. Core concepts and vocabulary
- **Centralized model** — platform/governance team creates objects, grants access, owns standards.
- **Federated (domain) model** — domain teams own their catalogs/schemas; central team sets guardrails.
- **Hybrid** — central metastore and shared standards, delegated catalog ownership.
- **Metastore admin** — account-level role managing the metastore; few people.
- **Catalog owner / schema owner** — delegated administrators.
- **Environment separation** — dev/test/prod as separate catalogs or workspaces.
- **Workspace–catalog binding** — limit which workspaces can use a catalog.
- **Infrastructure as code** — Terraform/bundles defining catalogs and grants.
- **Data product** — curated, owned dataset with SLAs, shared across domains.

### 3. How it works, step by step
1. Pick a model from organisation size, regulation and domain maturity.
2. Define the catalog layout (e.g. `<domain>_<env>` or `<env>` with domain schemas).
3. Assign owners (groups), not individuals; limit metastore admins.
4. Define standard roles: reader, writer, owner, steward per catalog/schema.
5. Codify with Terraform or SQL in Git; require reviews for grant changes.
6. Add guardrails: tags, naming, retention, data quality requirements, workspace bindings.
7. Review periodically with audit data and `SHOW GRANTS`.

| Model | Strength | Risk |
|---|---|---|
| Centralized | consistency, strong control | bottleneck, slower delivery |
| Federated | speed, domain expertise | inconsistency, duplicated effort |
| Hybrid | balance | needs clear contracts |

### 4. Worked example
```sql
-- environment-per-catalog, domain-per-schema (hybrid)
CREATE CATALOG prod;  CREATE CATALOG dev;
CREATE SCHEMA prod.sales;  CREATE SCHEMA prod.finance;

ALTER SCHEMA prod.sales   OWNER TO `sales-data-owners`;
ALTER SCHEMA prod.finance OWNER TO `finance-data-owners`;

GRANT USE CATALOG ON CATALOG prod TO `all-employees`;
GRANT USE SCHEMA, SELECT ON SCHEMA prod.sales TO `sales-readers`;
```
Reading it: domains administer their own schemas (grant to their readers), while the central team keeps ownership of the catalogs and enforces conventions. Production writes are only granted to service principals deployed via CI/CD.

### 5. Under the hood
Ownership and `MANAGE` allow delegated administration without metastore-admin rights. Workspace bindings restrict where a catalog can be accessed, so a prod catalog can be reachable only from prod workspaces even for authorised users. All delegation is reflected in the same grant tables, so central teams can audit any domain's decisions.

### 6. Performance and design implications
- Too many catalogs fragment discovery; too few blur ownership — typical sweet spot is environment × major domain.
- Automating grants avoids ticket queues in the federated model.
- Keep metastore admins to a small group with break-glass use.
- Use tags and system tables to monitor compliance across domains.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `ALTER … OWNER TO` | delegate | domain handover |
| `MANAGE` privilege | delegated admin | stewards |
| Workspace binding | restrict catalog use | prod isolation |
| Terraform provider | IaC for UC | all mature setups |
| System tables | oversight | audits |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Centralized — small org, high regulation | Many domains with specialised needs |
| Federated — large org, mature teams | Teams lack data-governance skills |
| Hybrid — most enterprises | Responsibilities are unclear |

### 9. Common mistakes
- Individuals as owners → bus factor → groups.
- Manual grants via UI → drift → IaC.
- Mixing dev and prod in one catalog with open access → accidents → separate and bind.
- Too many metastore admins → risk → minimal set.
- No review cycle → privilege creep → periodic access reviews.

### 10. 🎯 Interview kit
**30-second answer:** Governance models define who administers UC: centralized (platform team), federated (domains own catalogs/schemas), or hybrid. Use group owners, environment separation with workspace bindings, and infrastructure-as-code to scale control.

**Structure a longer answer:** compare models → catalog layout → roles → automation → monitoring.

**Likely follow-ups:** *Data mesh and UC?* *Dev vs prod isolation?* *Who is metastore admin?*

**Signals interviewers look for:** organisational thinking plus concrete UC mechanisms.

### 11. Check yourself
- [ ] Choose a model for a 50-person vs 5,000-person company.
- [ ] Propose catalog/schema naming for two domains and three environments.
- [ ] Explain workspace binding.
- [ ] List what to codify in Terraform.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Distributed Data Governance
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Chapter 8. Implementing Data Governance
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Implementing Governance: A Two-Part Problem
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Federated Data Governance
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › What's Your Role?
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Data Governance Models
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › The Data Asset Model
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — D
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Predefined Admin Roles and Responsibilities
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — T › U

