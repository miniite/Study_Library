---
id: "TOOLS/Databricks/01_Platform_and_Compute/Storage_DBFS_and_Mounts"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# DBFS, Mounts and Cloud Storage Access

**L4 Advanced** · [↑ Databricks Platform, Workspace and Compute](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** DBFS is a Databricks file-system layer over cloud object storage; mounts and the DBFS root are legacy conveniences, and governed access today goes through Unity Catalog external locations, volumes and managed tables.

### 1. The big picture
Spark needs file paths. Databricks provides `dbfs:/` paths so notebooks can read and write without cloud SDK code. Historically teams mounted buckets/containers into DBFS and stored data in the DBFS root. Because mounts share one credential across the workspace and bypass fine-grained governance, Databricks now recommends Unity Catalog storage credentials, external locations and volumes.

### 2. Core concepts and vocabulary
- **DBFS** — distributed file system abstraction; paths like `dbfs:/FileStore/...`.
- **DBFS root** — default storage bucket created with the workspace (for tmp files, not production data).
- **Mount** — `dbutils.fs.mount` mapping a cloud path to `/mnt/<name>` using a credential; visible to all workspace users.
- **Direct access** — reading `s3://`, `abfss://`, `gs://` URIs using cluster or UC credentials.
- **Storage credential / external location** — Unity Catalog objects granting governed access to a cloud path.
- **Volume** — UC object for non-tabular files (`/Volumes/catalog/schema/vol/...`).
- **Managed vs external table** — UC manages location and lifecycle vs you supply the path.
- **`dbutils.fs` / `%fs`** — file utilities in notebooks.

### 3. How it works, step by step
1. A path is resolved: `dbfs:/mnt/raw/x` → mount table → underlying cloud URI → object store call using the mount's credential.
2. Reads/writes go straight to object storage in parallel from workers; DBFS adds no data copy.
3. Under Unity Catalog, a table or volume access instead asks the metastore for a short-lived credential scoped to the registered location, checks the user's privileges, then reads.
4. Managed table data lives under the metastore/catalog/schema managed location; external tables point at an external location you control.
5. Legacy mounts and DBFS root remain but should be migrated: replace `/mnt/...` with UC external locations or volumes.

| Option | Governance | Use for |
|---|---|---|
| DBFS root | none | temp/scratch only |
| Mounts | workspace-wide credential | legacy; migrate |
| Direct URI + UC external location | per-user grants | external data |
| UC managed tables | full | new Delta tables |
| Volumes | full | files, models, images, CSV landing |

### 4. Worked example
```python
# Legacy
dbutils.fs.mount(source="abfss://raw@acct.dfs.core.windows.net/",
                 mount_point="/mnt/raw", extra_configs=configs)
display(dbutils.fs.ls("/mnt/raw"))

# Recommended
spark.read.format("json").load("/Volumes/main/landing/files/orders/")
```
```sql
CREATE EXTERNAL LOCATION raw_loc URL 'abfss://raw@acct.dfs.core.windows.net/'
  WITH (STORAGE CREDENTIAL raw_cred);
GRANT READ FILES ON EXTERNAL LOCATION raw_loc TO `data-engineers`;
```
Reading it: the mount works for every user and cluster that can see `/mnt/raw`, regardless of individual rights. The external location plus grant limits access to named principals and is auditable.

### 5. Under the hood
Mounts are metadata stored in the workspace; they embed credentials (service principal or SAS) used by every cluster. DBFS APIs wrap Hadoop FileSystem implementations for each cloud; `dbutils.fs.ls` lists via the object store API. Eventual-consistency concerns are largely gone on modern stores, but listing large prefixes remains slow, which is why Delta reads the transaction log instead of listing. Volumes expose a POSIX-like `/Volumes` path (FUSE) for tools that need local-style file access.

### 6. Performance and design implications
- Avoid millions of small files; use Delta and compaction.
- Put data in the same region as compute.
- Avoid FUSE `/dbfs` paths for heavy parallel reads; use Spark readers.
- Don't store production tables in the DBFS root — lifecycle and permissions are weak.
- Use lifecycle rules on landing zones.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `dbutils.fs.ls/cp/mv/rm` | file operations | exploration, small tasks |
| `dbutils.fs.mount/unmount/mounts` | legacy mounts | maintain old code |
| `CREATE EXTERNAL LOCATION` | register governed path | external data |
| `CREATE VOLUME` | managed file container | non-tabular files |
| `/Volumes/<c>/<s>/<v>/` | file path under UC | modern file access |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Volumes — governed files | You need table semantics (use tables) |
| External tables — data owned elsewhere | You want lifecycle managed by UC (managed tables) |
| Mounts — only while legacy code exists | New projects |

### 9. Common mistakes
- Putting prod data in DBFS root → hard to govern/recover → use UC locations.
- Mounting with an admin credential → everyone effectively admin → migrate to UC grants.
- `rm -r` on a table path via `dbutils` → table corrupted → use `DROP TABLE`/`VACUUM`.
- Hard-coding `/mnt` paths everywhere → painful migration → parameterise paths.
- Reading a directory of tiny files repeatedly → slow → convert to Delta.

### 10. 🎯 Interview kit
**30-second answer:** DBFS is an abstraction over object storage. Mounts and the DBFS root are legacy; today you use Unity Catalog external locations, volumes and managed tables, which give per-user governance and short-lived credentials.

**Structure a longer answer:** clarify (data type, governance) → options table → how access is resolved → migration path from mounts.

**Likely follow-ups:**
- *Why are mounts discouraged?* → shared credentials, no fine-grained control.
- *Volume vs table?* → files vs tabular.
- *Managed vs external?* → who owns the lifecycle.

**Signals interviewers look for:** governance awareness and migration plan.

### 11. Check yourself
- [ ] Explain how a `/mnt` path resolves to bytes.
- [ ] Convert a mount-based read to a volume or external location.
- [ ] Choose managed vs external for three datasets.
- [ ] List risks of DBFS root storage.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Discovering Databricks › Databricks File System (DBFS)
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Databricks File System (DBFS)
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Access to Databricks and Beyond
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Databricks Utilities
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Compute Engines for Lakehouse Architectures › Managed Open Source Versus Cloud Native Versus Third-Party Products
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › General storage
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Delta Sharing › Cloud Object Storage
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Compute Engines for Lakehouse Architectures › Other AWS services
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Data Lake Fundamentals

