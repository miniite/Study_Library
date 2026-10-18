---
id: "TOOLS/Databricks/01_Platform_and_Compute"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Databricks Platform, Workspace and Compute

**L3 Practitioner** · [↑ Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Platform and compute is the foundation of Databricks: how the platform is split into control and data planes, how clusters and serverless compute run work, where data is stored, and how code is authored and versioned.

### 1. The big picture
Every Databricks workflow rests on four decisions: *where* things run (architecture), *what* runs them (compute), *where data lives* (storage and governance), and *how code is written and shipped* (workspace, notebooks, Git). Getting these right early avoids cost overruns, security gaps and unmaintainable notebooks. This topic introduces each; the child lessons go deep.

### 2. Core concepts and vocabulary
- **Control plane / data plane** — vendor-managed services vs compute in your cloud (or serverless).
- **Workspace** — user environment; **account** — owner of workspaces and the Unity Catalog metastore.
- **Cluster / SQL warehouse / serverless** — compute choices.
- **DBR and Photon** — runtime and vectorised engine.
- **DBFS, volumes, external locations** — storage access layers.
- **Notebook, Git folder, bundle** — authoring and deployment units.
- **DBU** — billing unit for platform compute.

### 3. How it works, step by step
1. An admin creates an account, workspaces and a metastore in a chosen region and links cloud storage.
2. Users authenticate via SSO and get access through workspace and Unity Catalog permissions.
3. Developers write notebooks or files in Git folders; compute is attached (interactive) or defined in a job.
4. Compute starts in the data plane, reads and writes Delta tables in object storage, and shuts down when idle.
5. Costs accrue as DBUs plus cloud resources; tags and policies attribute and limit them.
6. Code is promoted through Git and deployed with jobs or bundles.

| Layer | Question it answers | Child lesson |
|---|---|---|
| Architecture | What runs where? | Platform Architecture |
| Compute | How much, what kind, how isolated? | Clusters and Compute |
| Storage | Where is data, who may access it? | Storage, DBFS and Mounts |
| Workspace | How is code written and versioned? | Workspace, Notebooks and Repos |

### 4. Worked example
Scenario: nightly sales ETL.
- Architecture: workspace in the same region as the storage account; Unity Catalog metastore attached.
- Compute: a *job cluster* (autoscale 2–8 workers, spot with fallback, auto-terminate) or serverless job compute.
- Storage: bronze/silver/gold managed Delta tables in Unity Catalog; raw files in a volume.
- Workspace: code in a Git folder, parameterised by `run_date`, deployed by a bundle and scheduled by a job.

Result: no always-on clusters, governed data, reviewed code, costs tagged by team.

### 5. Under the hood
The separation of planes means the control plane stores code and metadata while data never has to leave your cloud account. Compute is ephemeral: VMs are created from images (the runtime) and destroyed after use, so durable state must live in storage or Git, never on cluster disks. Governance is enforced by Unity Catalog issuing scoped credentials to compute, rather than by long-lived keys on clusters.

### 6. Performance and design implications
- Colocate region for workspace, metastore and storage.
- Match compute to workload; ephemeral job compute beats shared always-on clusters for cost and isolation.
- Make storage choices governance-first: managed tables and volumes over mounts.
- Treat notebooks as entry points, logic as modules.
- Use tags and policies from day one.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Cluster policies | limit size/cost | all shared workspaces |
| Auto-termination | stop idle compute | interactive clusters |
| UC external locations / volumes | governed storage | new data |
| Git folders + bundles | version and deploy | production code |
| Tags | cost attribution | chargeback |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Serverless — minimal admin, spiky loads | Custom networking or libraries needed |
| Classic — control over VMs and network | Small team without platform skills |
| Unity Catalog storage — governance | Legacy tools needing mounts (plan migration) |

### 9. Common mistakes
- Storing state on cluster local disks → lost on termination → use storage.
- Interactive clusters for scheduled jobs → cost and noisy neighbours → job compute.
- Mounts and DBFS root for production → weak governance → UC.
- Notebook-only production with no Git → irreproducible → Git folders and CI.
- Cross-region setups → latency and egress → colocate.

### 10. 🎯 Interview kit
**30-second answer:** Databricks separates a managed control plane from a data plane in your cloud. You choose compute (job clusters, SQL warehouses, serverless), keep data in governed storage via Unity Catalog, and manage code with notebooks in Git folders deployed through jobs or bundles.

**Structure a longer answer:** architecture → compute → storage → workspace workflow → cost and governance → example.

**Likely follow-ups:**
- *Where is my data?* → your storage.
- *How to cut cost?* → job compute, autoscale, spot, auto-terminate, tags.
- *How do you promote code?* → Git branches and bundles.

**Signals interviewers look for:** end-to-end thinking from architecture to deployment.

### 11. Check yourself
- [ ] Explain the four layers and which lesson covers each.
- [ ] Design the setup for a nightly ETL.
- [ ] Identify three production anti-patterns on this list.
- [ ] Describe how cost is controlled across layers.
<!-- explainer:end -->

## In this section (study in order)

1. [Databricks Platform Architecture](<Platform_Architecture/_index.md>) (L4 Advanced)
2. [Workspace, Notebooks and Git Folders](<Workspace_Notebooks_and_Repos/_index.md>) (L4 Advanced)
3. [Clusters, Pools and Serverless Compute](<Clusters_and_Compute/_index.md>) (L4 Advanced)
4. [DBFS, Mounts and Cloud Storage Access](<Storage_DBFS_and_Mounts/_index.md>) (L4 Advanced)

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Understanding the Databricks Platform
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Discovering Databricks › Introducing Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › The lakehouse architecture
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 1: Fundamentals of Data Engineering › Understanding the Databricks Workspace and Its Functionalities
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Discovering Databricks › Core Databricks concepts
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Databricks Constructs
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Exploring the Databricks Workspace
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Working with Notebooks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Setting Up a Databricks Workspace
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Compute Engines for Lakehouse Architectures › Chapter 5. Compute Engines for Lakehouse Architectures

