---
id: "TOOLS/Databricks/Unity_Catalog/03_Compute_and_Isolation/Catalog_Isolation_and_Workspace_Binding"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Catalog Isolation and Workspace Binding

**L4 Advanced** · [↑ Compute, Isolation and Managed Data](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Workspace binding restricts which workspaces can access a catalog (or external location/credential), so even a user with grants can't reach production data from a dev workspace.

### 1. The big picture
Because the UC metastore is shared by many workspaces, by default every attached workspace can see every catalog the user is granted. Isolation needs a second dimension besides *who*: *from where*. Catalog (and storage) binding adds that, supporting environment separation, regulated data zones and multi-team boundaries.

### 2. Core concepts and vocabulary
- **Workspace binding** — list of workspaces allowed to access a catalog (isolation mode `ISOLATED`) vs `OPEN` (all workspaces).
- **Read-only binding** — workspace may read but not write a catalog.
- **Securable bindings** — also available for storage credentials and external locations.
- **Isolation mode** — setting on the catalog.
- **Environment catalog** — `dev`, `test`, `prod` catalogs.
- **Data residency zone** — catalog tied to workspaces in a region/compliance boundary.
- **Defense in depth** — grants + bindings + network controls.

### 3. How it works, step by step
1. Create the catalog and set isolation mode to restrict access to bound workspaces.
2. Bind the permitted workspaces (read-write or read-only).
3. Grant privileges to groups as usual.
4. When a user queries from workspace W, UC checks both: is W bound to the catalog, and does the user hold the privilege? Both must be true.
5. Unbound workspaces don't even list the catalog.
6. Apply the same to external locations and storage credentials so raw storage can't be reached from other workspaces.

### 4. Worked example
Using the UI, REST API or Terraform (`databricks_workspace_binding`):
```hcl
resource "databricks_catalog" "prod" { name = "prod"  isolation_mode = "ISOLATED" }
resource "databricks_workspace_binding" "prod_ws" {
  securable_name = databricks_catalog.prod.name
  workspace_id   = var.prod_workspace_id
  binding_type   = "BINDING_TYPE_READ_WRITE"
}
resource "databricks_workspace_binding" "dev_ro" {
  securable_name = databricks_catalog.prod.name
  workspace_id   = var.dev_workspace_id
  binding_type   = "BINDING_TYPE_READ_ONLY"
}
```
Reading it: prod pipelines write from the prod workspace; developers can read samples from the dev workspace but cannot modify. Users in a sandbox workspace never see `prod`.

### 5. Under the hood
Bindings are metadata on the securable evaluated at authorization time alongside privileges. Because they're enforced by the metastore, they apply to every compute type attached to the workspace. They do not replace cloud network controls: a user with direct cloud credentials could still bypass UC, hence binding the storage credential/external location too.

### 6. Performance and design implications
- No query overhead; it is a metadata check.
- Plan workspace topology (per env or team) before bindings.
- Use read-only bindings for safe data sharing between environments.
- Manage in Terraform to keep drift out.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Isolation mode `ISOLATED` | restrict to bound workspaces | prod, regulated data |
| Binding type read-write / read-only | access level | env separation |
| Bindings on external locations | protect storage | regulated storage |
| `databricks_workspace_binding` | IaC | all setups |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Strict prod/dev separation | Single workspace org (little benefit) |
| Regulated data zones | You rely on cross-workspace sharing broadly (use Delta Sharing) |

### 9. Common mistakes
- Leaving catalogs `OPEN` → prod reachable from dev → isolate.
- Binding the catalog but not its external location → storage path still usable → bind both.
- Forgetting the grants (binding ≠ permission) → denied → grant too.
- Hand-editing bindings → drift → IaC.
- Read-write binding on dev for prod → accidental writes → read-only.

### 10. 🎯 Interview kit
**30-second answer:** Workspace binding limits which workspaces can use a catalog or storage object; access requires both a binding and a privilege. It enforces environment isolation across a shared metastore.

**Structure a longer answer:** problem (shared metastore) → binding mechanism → read-only use → storage binding → IaC.

**Likely follow-ups:** *Binding vs grants?* *Cross-env read?* *Why bind external locations?*

**Signals interviewers look for:** defense in depth.

### 11. Check yourself
- [ ] Isolate prod with a read-only dev binding.
- [ ] Explain the dual check at query time.
- [ ] List what must be bound for full isolation.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Catalog to Workspace Binding
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Catalog as the Namespace
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Data Isolation at Catalog and Schema Level
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — T › U
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Binding Unity Catalog securables with workspaces
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Default Catalog
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Unity Catalog in Action
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Workspace group migration
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Data Catalogs
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — B › C

