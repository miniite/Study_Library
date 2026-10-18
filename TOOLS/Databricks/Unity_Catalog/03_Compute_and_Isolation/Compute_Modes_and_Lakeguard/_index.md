---
id: "TOOLS/Databricks/Unity_Catalog/03_Compute_and_Isolation/Compute_Modes_and_Lakeguard"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Compute Modes and Lakeguard

**L4 Advanced** · [↑ Compute, Isolation and Managed Data](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog enforcement depends on the compute's access mode — standard (shared, isolated by Lakeguard) or dedicated (single principal) — and Lakeguard sandboxes user code so governance holds even on shared clusters.

### 1. The big picture
Governance is meaningless if user code can read around it. On a shared Spark cluster, user code could try to access other users' data, credentials or the file system. Lakeguard is the isolation technology that runs user code in sandboxes, so a shared cluster can safely enforce row filters, column masks and privileges. Choosing the right access mode defines what features and isolation you get.

### 2. Core concepts and vocabulary
- **Access mode** — cluster security setting: *standard* (formerly shared) or *dedicated* (formerly single user), plus legacy no-isolation.
- **Standard access mode** — multiple users share compute; UC enforced; user code isolated.
- **Dedicated access mode** — compute assigned to one user or group; broader language/library freedom.
- **Lakeguard** — sandboxing of user code (Python/Scala UDFs, executors) in isolated containers/processes separated from the Spark engine and other users.
- **Fine-grained access control (FGAC)** — row filters, column masks, dynamic views.
- **Serverless compute** — managed, always standard-like isolation.
- **SQL warehouses** — UC-enforced by design.
- **Legacy no-isolation shared** — no UC enforcement; avoid.

### 3. How it works, step by step
1. User picks compute with an access mode (or serverless/warehouse).
2. On standard mode, the engine runs in a trusted environment; each user's code runs in its own sandbox with restricted network, file-system and credential access.
3. Data access goes through the UC-enabled engine, which checks privileges and applies filters/masks before data reaches user code.
4. On dedicated mode, queries touching tables with FGAC are served via a managed filtering service (serverless) or are blocked, depending on runtime, because the user has full machine access.
5. Credentials for storage are vended per request, never exposed as long-lived keys.

| Mode | Isolation | Best for |
|---|---|---|
| Standard | Lakeguard sandboxes between users | shared interactive work, BI, most ETL |
| Dedicated | one principal owns the machine | ML, GPUs, custom libs/init scripts, R, RDD APIs |
| Serverless | managed isolation | spiky workloads |
| No isolation (legacy) | none | avoid |

### 4. Worked example
```json
{ "cluster_name": "team-shared",
  "data_security_mode": "USER_ISOLATION",      // standard access mode
  "spark_version": "15.4.x-scala2.12" }

{ "cluster_name": "ml-gpu-alice",
  "data_security_mode": "SINGLE_USER",         // dedicated
  "single_user_name": "alice@corp.com" }
```
Reading it: analysts and engineers share the first cluster and see only what UC lets them, with Python UDFs running in sandboxes. Alice's GPU cluster runs ML libraries needing full access; queries on tables with row filters are handled by the service-side filtering or require different compute.

### 5. Under the hood
Lakeguard separates the "trusted" engine (Spark driver/executor core, UC client) from "untrusted" user code (UDFs, Python processes), using container-level isolation, restricted system calls and network policies. User code communicates with the engine over narrow APIs; it cannot read the driver's memory, cloud metadata endpoints or other users' temp files. This is what permits multi-user clusters without trusting every user's code. Dedicated mode forgoes isolation between processes but ties the machine to one identity (a group can be the assigned principal, with its permissions combined carefully).

### 6. Performance and design implications
- Standard mode has small overhead for sandboxed UDFs; prefer built-in functions.
- Some libraries, init scripts, JVM access or RDD APIs are restricted in standard mode.
- Use standard/serverless by default; dedicated only when required.
- Right-size shared clusters; many users increase contention.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `data_security_mode` (`USER_ISOLATION` / `SINGLE_USER`) | access mode | cluster config |
| Cluster policies | enforce modes | governance |
| Serverless / SQL warehouse | managed isolation | BI, jobs |
| Lakeguard-enabled runtime | sandboxing | automatic on standard |
| FGAC features | filters, masks | sensitive data |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Standard — shared teams, governed data | Need arbitrary system access/libraries |
| Dedicated — ML/GPU/custom env | Many users would each need a cluster (cost) |
| Serverless | Custom network or OS-level needs |

### 9. Common mistakes
- Legacy no-isolation clusters with UC data → bypass → disallow via policy.
- Dedicated clusters for everyone → cost sprawl → standard where possible.
- Assuming FGAC works the same in all modes → check runtime support.
- Heavy Python UDFs on standard mode → sandbox overhead → built-ins.
- Putting secrets in init scripts → exposure → secret scopes.

### 10. 🎯 Interview kit
**30-second answer:** Access mode decides how UC is enforced on compute. Standard mode shares a cluster safely using Lakeguard sandboxes for user code; dedicated mode assigns the machine to one principal for workloads needing full access. Serverless and warehouses provide managed isolation.

**Structure a longer answer:** problem (user code vs governance) → Lakeguard → modes compared → policy to enforce.

**Likely follow-ups:** *Why not allow no-isolation?* *FGAC on dedicated?* *UDF cost?*

**Signals interviewers look for:** link between compute and enforceable governance.

### 11. Check yourself
- [ ] Pick the mode for BI, GPU ML and shared ETL.
- [ ] Explain what Lakeguard isolates.
- [ ] Write a policy that forbids no-isolation clusters.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Isolation using Unity Catalog Lakeguard in standard or shared access mode
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Standard or Shared Access
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Unity Catalog Lakeguard for standard cluster
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Single user or dedicated access mode for elevated privileges
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Lakeguard
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Unity Catalog Lakeguard for dedicated cluster
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Dedicated or Single User Access
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Limitations of dedicated access mode
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 6. Configuring the access mode
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Isolation at cluster level

