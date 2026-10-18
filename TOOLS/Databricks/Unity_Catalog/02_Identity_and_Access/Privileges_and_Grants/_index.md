---
id: "TOOLS/Databricks/Unity_Catalog/02_Identity_and_Access/Privileges_and_Grants"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Privileges, Grants and Ownership

**L4 Advanced** · [↑ Identity and Access Control](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog uses SQL `GRANT`/`REVOKE` of specific privileges on securable objects, with inheritance down the hierarchy and ownership as the all-powerful default — design them with groups and least privilege.

### 1. The big picture
Privileges answer "what can this principal do to this object?". UC's model is deny-by-default: nothing is accessible until granted. Because objects nest, a single grant at schema or catalog level covers current and future children, which keeps policy compact.

### 2. Core concepts and vocabulary
- **Privilege** — permission such as `SELECT`, `MODIFY`, `CREATE TABLE`, `USE CATALOG`, `USE SCHEMA`, `EXECUTE`, `READ VOLUME`, `WRITE VOLUME`, `CREATE SCHEMA`, `ALL PRIVILEGES`, `MANAGE`.
- **Securable** — object being protected.
- **Principal** — user, group, service principal.
- **Inheritance** — a grant on a container applies to contained objects.
- **Ownership** — owner can grant, alter, drop; transfer with `ALTER … OWNER TO`.
- **`USE` privileges** — traversal rights needed on parent catalog/schema.
- **Row filter / column mask** — policy functions limiting rows or masking values.
- **Dynamic view** — view that varies output by group membership.
- **Grant option** — privilege to re-grant (`WITH GRANT OPTION`); `MANAGE` is the modern admin privilege.

### 3. How it works, step by step
1. Query arrives with identity and group memberships.
2. UC checks `USE CATALOG` and `USE SCHEMA` on parents.
3. It checks the object privilege (e.g. `SELECT`) at the object or via inheritance from schema/catalog/metastore.
4. If the object is a view, it checks the view's privilege; the view owner's access to base tables decides whether the query can read underlying data.
5. Row filters and column masks are applied to results.
6. Allowed → credential vended and query runs; denied → error; the decision is audited.

| Level | Typical grant | Use |
|---|---|---|
| Catalog | `USE CATALOG`, `CREATE SCHEMA` | access to a domain |
| Schema | `USE SCHEMA`, `SELECT`, `MODIFY`, `CREATE TABLE` | team permissions |
| Table/view | `SELECT`, `MODIFY` | exceptions |
| Volume | `READ VOLUME`, `WRITE VOLUME` | files |
| Function/model | `EXECUTE` | UDFs, ML |

### 4. Worked example
```sql
GRANT USE CATALOG ON CATALOG prod TO `analysts`;
GRANT USE SCHEMA, SELECT ON SCHEMA prod.sales TO `analysts`;
GRANT SELECT, MODIFY, CREATE TABLE ON SCHEMA prod.sales TO `sales-etl-sp`;
REVOKE SELECT ON TABLE prod.sales.salaries FROM `analysts`;      -- exception

-- Row filter and column mask
CREATE FUNCTION prod.sec.region_filter(region STRING)
  RETURN is_account_group_member('global') OR region = 'EU';
ALTER TABLE prod.sales.orders SET ROW FILTER prod.sec.region_filter ON (region);

SHOW GRANTS ON SCHEMA prod.sales;
```
Reading it: analysts read everything in `sales` except the revoked table; with the row filter, non-global users see only EU rows. Note: a schema-level `REVOKE` cannot remove one table when the grant is inherited from the schema; restructure or use a separate schema/view.

### 5. Under the hood
Grants are rows in the metastore keyed by (principal, securable, privilege); effective access is the union of direct and inherited grants over the user's identities. Row filters and masks are SQL UDFs evaluated per query and inlined into the plan. Ownership is not a privilege but implicit full control; for production assets, make a group or service principal the owner rather than an individual.

### 6. Performance and design implications
- Grant at schema/catalog level to groups; use table-level only for exceptions.
- Avoid dynamic views that call expensive functions per row.
- Row filters/masks can inhibit some optimisations; apply sparingly.
- Automate grants as code (SQL scripts, Terraform) and review via `SHOW GRANTS`.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `GRANT … TO` / `REVOKE … FROM` | manage access | always |
| `SHOW GRANTS ON/TO` | inspect | audits |
| `ALTER … OWNER TO` | transfer ownership | handover |
| `SET ROW FILTER` / `SET MASK` | fine-grained security | PII, tenancy |
| `ALL PRIVILEGES` | all current privileges | admin groups, sparingly |
| `information_schema.*_privileges` | query grants | reporting |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Schema-level grants — simplicity | You need per-table differences (split schemas) |
| Row filters/masks — one table, many audiences | Separate curated copies are cheaper to reason about |
| Dynamic views — legacy-compatible | New work (prefer filters/masks) |

### 9. Common mistakes
- Forgetting `USE CATALOG`/`USE SCHEMA` → access denied despite `SELECT`.
- Granting to users → drift → groups.
- Using `ALL PRIVILEGES` broadly → over-exposure → specific privileges.
- Individuals as owners → orphaned objects → group/SP owners.
- Expecting `REVOKE` on a child to undo an inherited grant → still allowed → restructure.

### 10. 🎯 Interview kit
**30-second answer:** UC is deny-by-default with SQL grants on securables to groups. Privileges inherit downward, `USE CATALOG/SCHEMA` are needed for traversal, owners have full control, and row filters and column masks add fine-grained control.

**Structure a longer answer:** check flow → hierarchy and inheritance → least-privilege patterns → fine-grained security → automation.

**Likely follow-ups:** *Why can't I see a table after SELECT grant?* *Ownership vs MANAGE?* *Filter vs dynamic view?*

**Signals interviewers look for:** inheritance understanding, groups, least privilege.

### 11. Check yourself
- [ ] Give analysts read access to a schema and ETL write access.
- [ ] Add a regional row filter.
- [ ] Explain why a grant may not work without USE privileges.
- [ ] Show current grants for an object.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Privileges Versus Permissions
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Governing Data Access with SQL Grants
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Object privileges
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Granting privileges by role
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Data Sharing and Collaboration › Ownership and Privileges
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Data Assets and Access
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Code-Based Question
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — N › O
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Granting privileges to an individual user
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Reviewing and modifying permissions

