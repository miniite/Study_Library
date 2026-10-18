---
id: "TOOLS/Databricks/Unity_Catalog/02_Identity_and_Access/Storage_Credentials_and_External_Locations"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Storage Credentials and External Locations

**L4 Advanced** · [↑ Identity and Access Control](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A storage credential wraps a cloud identity (IAM role, managed identity, service account) and an external location binds it to a cloud path, letting Unity Catalog grant governed access to storage without sharing cloud keys.

### 1. The big picture
Data physically lives in cloud storage. UC must read and write it without giving every user cloud permissions. The solution is two securable objects: a **storage credential** (the identity UC assumes) and an **external location** (a path plus the credential allowed for it). Users receive UC grants on the external location or on tables built there, never raw cloud access.

### 2. Core concepts and vocabulary
- **Storage credential** — UC object referencing a cloud identity: AWS IAM role, Azure managed identity/access connector, GCP service account.
- **External location** — cloud URL (`s3://…`, `abfss://…`, `gs://…`) + storage credential.
- **External table** — table whose files are at an external location.
- **Managed location** — UC-controlled root for managed tables (metastore/catalog/schema).
- **Privileges on locations** — `READ FILES`, `WRITE FILES`, `CREATE EXTERNAL TABLE`, `CREATE EXTERNAL VOLUME`, `CREATE MANAGED STORAGE`.
- **Path overlap rule** — external locations should not overlap each other or managed locations.
- **Credential vending** — short-lived, path-scoped tokens created from the credential.
- **Access connector (Azure)** — managed identity resource used as the credential.

### 3. How it works, step by step
1. Cloud admin creates the identity and grants it access to a bucket/container (least privilege).
2. UC admin creates a **storage credential** referencing that identity (and trust relationship is validated).
3. UC admin creates an **external location** for a path using the credential and runs validation.
4. Grants: `READ FILES`/`WRITE FILES` for ad-hoc access; `CREATE EXTERNAL TABLE` for table creators.
5. A user queries a table or path: UC checks privileges, then uses the credential to mint a temporary token for exactly that path.
6. Compute reads/writes directly in storage with the token; the access is audited.

### 4. Worked example
```sql
CREATE STORAGE CREDENTIAL raw_cred
  WITH (AZURE_MANAGED_IDENTITY = (ACCESS_CONNECTOR_ID = '/subscriptions/…/accessConnectors/uc-conn'));

CREATE EXTERNAL LOCATION raw_loc
  URL 'abfss://raw@mystorage.dfs.core.windows.net/'
  WITH (STORAGE CREDENTIAL raw_cred);

GRANT READ FILES, CREATE EXTERNAL TABLE ON EXTERNAL LOCATION raw_loc TO `data-engineers`;

CREATE TABLE prod.bronze.events
  LOCATION 'abfss://raw@mystorage.dfs.core.windows.net/events/';

LIST 'abfss://raw@mystorage.dfs.core.windows.net/events/';   -- requires READ FILES
```
Reading it: engineers need no Azure RBAC on the container; UC acts through the access connector. If a path outside any external location is used, UC denies access.

### 5. Under the hood
The credential's trust relationship allows only the UC service (and your account) to assume the identity, with external-ID protection on AWS. Tokens are scoped to the requested path prefix and live minutes. Path-based rules mean the *most specific* external location covering a path governs access; overlapping locations are rejected to avoid ambiguity. Managed storage uses the same mechanism but is created implicitly.

### 6. Performance and design implications
- One credential per trust boundary (environment/domain), several locations beneath it.
- Grant least cloud access to the identity (specific containers, not whole accounts).
- Keep storage in the same region as the metastore and compute.
- Don't mix external locations and legacy mounts for the same path — bypasses governance.
- Validate locations after creation to catch permission problems early.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE STORAGE CREDENTIAL` | register identity | setup |
| `CREATE EXTERNAL LOCATION` | register path | external data |
| `GRANT READ FILES / WRITE FILES` | direct path access | ingestion, exploration |
| `CREATE EXTERNAL TABLE` privilege | table creation | engineers |
| `VALIDATE`/test location | check permissions | after creation |
| `SHOW EXTERNAL LOCATIONS` | inspect | audits |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| External location — data shared with other systems | Data only used in Databricks (managed tables simplify) |
| Credential per environment | One credential for all (blast radius) |
| Volumes on external location — file access | Tabular data needing table governance |

### 9. Common mistakes
- Overlapping locations → creation fails or ambiguity → design disjoint paths.
- Over-privileged cloud role → data exposure → least privilege.
- Granting `WRITE FILES` broadly → accidental deletes → limit to pipelines.
- Continuing to use mounts → ungoverned → migrate.
- Region mismatch → latency/egress → colocate.

### 10. 🎯 Interview kit
**30-second answer:** A storage credential is UC's handle to a cloud identity; an external location ties it to a path. Users get UC grants, UC vends short-lived path-scoped tokens, so no cloud keys are shared and access is audited.

**Structure a longer answer:** problem → two objects → grant model → token flow → design guidelines.

**Likely follow-ups:** *External vs managed table?* *Why no overlap?* *Credential scoping?*

**Signals interviewers look for:** least privilege, understanding of vending.

### 11. Check yourself
- [ ] Set up credential, location and grant for a landing zone.
- [ ] Explain how a read is authorised end to end.
- [ ] Say when to use external vs managed tables.
- [ ] List risks of mounts.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Decoupled Storage Credentials
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › External Locations: Things to Keep in Mind
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: Managed Identity
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 10: Data Security and Governance › Implementing Key Management and Secure Credential Storage Practices
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — M
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Credential passthrough
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Data in transit
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Credential Vending
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 3Connecting to Storage › CHAPTER 3Connecting to Storage(#contents.xhtmlch03a)

