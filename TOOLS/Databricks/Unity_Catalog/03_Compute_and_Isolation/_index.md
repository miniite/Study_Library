---
id: "TOOLS/Databricks/Unity_Catalog/03_Compute_and_Isolation"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Compute, Isolation and Managed Data

**L3 Practitioner** · [↑ Unity Catalog](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Compute and isolation covers how governance holds up in practice: where code runs (access modes and Lakeguard), which workspaces may reach which catalogs (bindings), and how data objects are stored (managed/external tables and volumes).

### 1. The big picture
Privileges alone don't make data safe. The compute running a user's code, the workspace they come from and the storage layout all affect whether policy can be bypassed. This section ties the enforcement environment to the governance model.

### 2. Core concepts and vocabulary
- **Access mode / Lakeguard** — sandboxed shared compute vs dedicated.
- **Workspace binding** — where a catalog is reachable from.
- **Managed vs external, volumes** — storage ownership and lifecycle.

### 3. How it works, step by step
1. Pick compute whose access mode supports UC enforcement.
2. Bind catalogs and storage objects to the right workspaces.
3. Store data as managed tables (or external when necessary) and files in volumes.
4. UC checks identity, binding, privileges and filters per request.

| Concern | Lesson |
|---|---|
| Where can code run safely? | Compute Modes and Lakeguard |
| Where can data be reached from? | Catalog Isolation and Workspace Binding |
| How is data stored and owned? | Volumes and Table Types |

### 4. Worked example
Production setup: `prod` catalog is `ISOLATED` and bound to the prod workspace; pipelines run on serverless or standard-mode job compute as a service principal; tables are managed, landing files sit in a managed volume; dev gets a read-only binding for troubleshooting.

### 5. Under the hood
All three controls are evaluated by the metastore/engine at request time. Lakeguard prevents user code from bypassing the engine; bindings prevent the wrong workspace from asking; managed storage prevents direct file access by paths.

### 6. Performance and design implications
Default to standard/serverless compute, managed storage and isolated prod catalogs. Reserve dedicated compute and external locations for justified exceptions.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `data_security_mode` | compute isolation | cluster policies |
| Workspace binding | catalog scope | environments |
| `CREATE VOLUME`, managed tables | governed storage | default |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Strict isolation | Small team with one workspace |
| Managed storage | Multi-engine writers |

### 9. Common mistakes
- No-isolation clusters on UC data.
- Open catalogs across all workspaces.
- Treating external storage as ungoverned.

### 10. 🎯 Interview kit
**30-second answer:** To make governance enforceable, use UC-aware compute modes (standard with Lakeguard, dedicated, serverless), restrict catalogs to the right workspaces, and keep data in managed tables and volumes whose storage UC controls.

**Structure a longer answer:** threats → compute → workspace → storage → example.

**Likely follow-ups:** *How could a user bypass governance?* *What does Lakeguard do?*

**Signals interviewers look for:** defense in depth.

### 11. Check yourself
- [ ] List three bypass paths and the control that closes each.
- [ ] Design isolation for dev/prod.
<!-- explainer:end -->

## In this section (study in order)

1. [Compute Modes and Lakeguard](<Compute_Modes_and_Lakeguard/_index.md>) (L4 Advanced)
2. [Catalog Isolation and Workspace Binding](<Catalog_Isolation_and_Workspace_Binding/_index.md>) (L4 Advanced)
3. [Volumes, Managed and External Tables](<Volumes_and_Table_Types/_index.md>) (L4 Advanced)

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Compute Modes in Unity Catalog
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Configuring DLT Pipelines › Compute
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — B › C
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Permissions Management
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Design Questionnaire
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Dedicated or Single User Access
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — D
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Being Compliant with Regulatory Standards › Architecture Best Practices for Handling Sensitive Data
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Data Reliability, Stewards, and Permissions Management
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Data Independence

