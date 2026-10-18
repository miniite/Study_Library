---
id: "TOOLS/Databricks/Unity_Catalog/02_Identity_and_Access"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Identity and Access Control

**L3 Practitioner** · [↑ Unity Catalog](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Identity and access in Unity Catalog combines account-level identities (SSO, SCIM, groups, service principals), SQL privileges with inheritance, governance operating models, and brokered storage access via credentials and external locations.

### 1. The big picture
Four layers decide whether a request succeeds: *who* you are (identity), *what* you may do (privileges), *how* the organisation delegates control (governance model) and *how storage is reached* (credentials and locations). Misconfiguring any one produces either denials or over-exposure.

### 2. Core concepts and vocabulary
- **Principal** — user, group, service principal.
- **Privilege / securable / inheritance** — permission model.
- **Owner / `MANAGE`** — delegated administration.
- **Storage credential / external location** — path-level cloud access.
- **Least privilege** — grant only what's needed.

### 3. How it works, step by step
1. IdP provisions groups via SCIM; users sign in with SSO.
2. Admins grant privileges to groups on catalogs/schemas.
3. Domain owners administer within their scope.
4. At query time UC checks `USE` + object privileges, applies filters/masks.
5. UC assumes the storage credential and vends a token to read the data.
6. Audit and lineage record the access.

| Layer | Child lesson |
|---|---|
| Who | Identities and SSO |
| What | Privileges and Grants |
| Who administers | Governance Models |
| Where data is reached | Storage Credentials and External Locations |

### 4. Worked example
```sql
GRANT USE CATALOG ON CATALOG prod TO `analysts`;
GRANT USE SCHEMA, SELECT ON SCHEMA prod.sales TO `analysts`;
GRANT READ FILES ON EXTERNAL LOCATION raw_loc TO `data-engineers`;
SHOW GRANTS ON CATALOG prod;
```
Reading it: analysts read governed tables without cloud rights; engineers read raw files through the external location; every grant is visible and auditable.

### 5. Under the hood
Authorization data lives in the metastore; group membership comes from the account; storage tokens are minted just in time. This design keeps long-lived secrets out of compute and users' hands.

### 6. Performance and design implications
Design groups first, hierarchy second, grants third. Automate with code. Review access regularly.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `GRANT` / `REVOKE` / `SHOW GRANTS` | manage and inspect | daily |
| Service principals | automation | jobs |
| External locations | governed storage | external data |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Group-based grants at schema level | Per-user exceptions proliferate |
| Domain delegation | No audit of delegated decisions |

### 9. Common mistakes
- Granting to individuals.
- Missing `USE` privileges.
- Over-privileged cloud roles.
- Jobs under personal identities.

### 10. 🎯 Interview kit
**30-second answer:** Users sign in via SSO and are provisioned into account groups; UC privileges on securables are granted to groups with inheritance; storage is reached through credentials and external locations that vend short-lived tokens, all audited.

**Structure a longer answer:** identity → authorization → delegation → storage access → audit.

**Likely follow-ups:** *Why service principals?* *How does a table read get authorised?*

**Signals interviewers look for:** end-to-end security flow.

### 11. Check yourself
- [ ] Trace a SELECT through identity, privilege and storage checks.
- [ ] Design groups and grants for two teams.
- [ ] Identify three over-exposure risks.
<!-- explainer:end -->

## In this section (study in order)

1. [Identities, Groups, SCIM and SSO](<Identities_and_SSO/_index.md>) (L4 Advanced)
2. [Privileges, Grants and Ownership](<Privileges_and_Grants/_index.md>) (L4 Advanced)
3. [Storage Credentials and External Locations](<Storage_Credentials_and_External_Locations/_index.md>) (L4 Advanced)
4. [Governance Models and Admin Roles](<Governance_Models/_index.md>) (L4 Advanced)

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Chapter 5. Access Controls and Permissions Model
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Identity and Access Management
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Databricks Identities
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Chapter 3.  Identity Management
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Databricks Securables
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Authorization
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Orchestrating Workflows › Managing permissions
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Cloud Object Store Access Controls
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Identity Provisioning
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — E › I

