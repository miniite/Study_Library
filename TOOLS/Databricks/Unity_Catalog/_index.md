---
id: "TOOLS/Databricks/Unity_Catalog"
level: 3
type: "topic"
---

# Unity Catalog

**L3 Topic** · 0 concepts · [↑ Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog is Databricks' unified governance layer: one account-level metastore that controls access, isolates environments, tracks lineage and audit, shares data, and extends to AI assets and compliance.

### 1. The big picture
The topic is organised in five stages: foundations (why and what), identity and access (who may do what), compute and isolation (where it runs safely), observability and sharing (see and extend), and AI, compliance and adoption (apply it to regulation, models and legacy estates). Read in order for a full picture; each stage builds on the previous.

### 2. Core concepts and vocabulary
- **Metastore → catalog → schema → object** hierarchy.
- **Principals, privileges, ownership, inheritance.**
- **Storage credentials, external locations, volumes, managed/external tables.**
- **Access modes, Lakeguard, workspace binding.**
- **Lineage, system tables, monitoring, Delta Sharing.**
- **AI governance, GDPR, HMS migration.**

### 3. How it works, step by step
1. Establish the metastore and hierarchy (Foundations).
2. Connect identities and define grants and delegation (Identity and Access).
3. Choose compute modes, bind workspaces and storage types (Compute and Isolation).
4. Turn on observability and set up sharing (Observability and Sharing).
5. Apply to AI assets, compliance duties and legacy migration (AI, Compliance and Adoption).

| Stage | Question |
|---|---|
| 01 Foundations | What is governance and how is UC structured? |
| 02 Identity and Access | Who may do what, and how is storage reached? |
| 03 Compute and Isolation | How is enforcement kept intact on compute and across workspaces? |
| 04 Observability and Sharing | What happened, is it healthy, who outside can see it? |
| 05 AI, Compliance, Adoption | How does it apply to models, laws, and legacy? |

### 4. Worked example
Rollout for a mid-size company: create the regional metastore; define catalogs `prod`, `dev`; sync identity groups; grant schema-level access; isolate `prod` to prod workspaces on standard-mode job compute; enable system tables with audit dashboards; migrate Hive tables by domain; tag PII and mask; register ML models with approval aliases.

### 5. Under the hood
One metastore service authorises every request, vends scoped storage credentials, and emits lineage and audit events that surface as system tables. Compute enforces the decisions (Lakeguard), workspace bindings add network-of-trust boundaries, and sharing extends the same controls outside.

### 6. Performance and design implications
Design hierarchy and groups first; grant at high levels to groups; use managed storage; automate with IaC; monitor via system tables.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `GRANT` / `SHOW GRANTS` | access control | daily |
| `CREATE CATALOG … MANAGED LOCATION` | isolation | domains/environments |
| `system.access.*` | audit/lineage | investigation |
| `CREATE SHARE` | external access | partners |
| `SYNC` | migration | adoption |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Central UC governance | Tiny single-user sandbox |
| Managed storage by default | Multi-engine writers (external) |

### 9. Common mistakes
- Granting to individuals.
- No workspace binding for prod.
- Legacy mounts and no-isolation clusters left in place.
- Treating DELETE as erasure.

### 10. 🎯 Interview kit
**30-second answer:** Unity Catalog is the single governance plane: hierarchy and privileges for access, credentials for storage, access modes and bindings for isolation, lineage and system tables for visibility, Delta Sharing for external access, and the same model extended to AI assets and compliance.

**Structure a longer answer:** structure → access → enforcement → visibility → sharing → AI/compliance/migration.

**Likely follow-ups:** *HMS vs UC?* *How is a query authorised end to end?* *How would you roll it out?*

**Signals interviewers look for:** end-to-end coherence.

### 11. Check yourself
- [ ] Trace a query from SSO login to storage read.
- [ ] Draft a rollout plan.
- [ ] Name the five stages and their purpose.
<!-- explainer:end -->

## Further reading (references)

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — chapters: Identity Management; Open Access; Chapter 12. The Future of Unity Catalog; Business User-Friendly Interface; B; D; E; I; M; O; Q; T; V; About the Authors

