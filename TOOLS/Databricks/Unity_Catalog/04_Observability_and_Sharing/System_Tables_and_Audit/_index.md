---
id: "TOOLS/Databricks/Unity_Catalog/04_Observability_and_Sharing/System_Tables_and_Audit"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# System Tables and Audit Logs

**L4 Advanced** · [↑ Observability, Discovery and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** System tables are Databricks-hosted, read-only Delta tables in the `system` catalog that expose audit logs, billing, lineage, compute and query history, so you can monitor and investigate with plain SQL.

### 1. The big picture
Governance needs evidence: who accessed what, who changed a permission, what did it cost. Instead of exporting logs to external tools first, Databricks publishes operational data as tables in your metastore. Access is granted like any other UC object, and the data spans all workspaces in the account.

### 2. Core concepts and vocabulary
- **`system` catalog** — contains schemas such as `access`, `billing`, `compute`, `lakeflow`, `query`, `storage`, `marketplace`.
- **`system.access.audit`** — events across the account: logins, grants, table access, job runs, secrets use.
- **`system.access.table_lineage` / `column_lineage`** — lineage events.
- **`system.billing.usage` / `list_prices`** — DBU consumption and prices.
- **`system.compute.clusters` / `node_timeline`** — cluster configuration and utilisation.
- **`system.query.history`** — SQL warehouse/serverless query records.
- **`system.lakeflow.*`** — jobs and pipeline runs.
- **Schema enablement** — an account admin enables each system schema for the metastore.
- **Retention** — typically ~365 days of history.
- **Audit event** — record with `service_name`, `action_name`, `user_identity`, `request_params`, `response`.

### 3. How it works, step by step
1. A metastore admin enables the needed system schemas (API/CLI/Terraform).
2. Databricks populates the tables continuously (some with latency of minutes to hours).
3. An admin grants `USE`/`SELECT` on specific schemas to auditors, FinOps and platform groups.
4. Teams query with SQL, build dashboards and alerts, and join tables (e.g. billing with job runs).
5. Incident or compliance questions are answered by filtering `audit` by user, object or time.

### 4. Worked example
```sql
-- who read or modified permissions on a sensitive table in the last 7 days?
SELECT event_time, user_identity.email, action_name, request_params
FROM system.access.audit
WHERE event_date >= current_date() - 7
  AND service_name = 'unityCatalog'
  AND (request_params.full_name_arg = 'prod.hr.employees'
       OR action_name IN ('updatePermissions'))
ORDER BY event_time DESC;

-- cost by job
SELECT u.usage_metadata.job_id, sum(u.usage_quantity * p.pricing.default) AS est_cost
FROM system.billing.usage u
JOIN system.billing.list_prices p ON u.sku_name = p.sku_name
 AND u.usage_start_time BETWEEN p.price_start_time AND coalesce(p.price_end_time, current_timestamp())
WHERE u.usage_date >= current_date() - 30 AND u.usage_metadata.job_id IS NOT NULL
GROUP BY 1 ORDER BY est_cost DESC;
```
Reading it: the first answers an access-review question with identities and actions; the second ranks jobs by estimated spend using list prices (actual discounts may differ).

### 5. Under the hood
System tables are shared Delta tables maintained by Databricks and exposed via Delta Sharing-like internals; you cannot write to them. The audit log captures control-plane and UC data-plane events; some data access events require UC-governed compute. Tables are partitioned by date (`event_date`/`usage_date`), so always filter by date for performance. Column names and availability evolve — check the schema docs for your cloud.

### 6. Performance and design implications
- Always filter on the date partition column.
- Materialise common reports into your own gold tables to avoid repeated scans.
- Grant least privilege: audit data itself is sensitive.
- Build alerts (SQL alerts) on suspicious events: mass downloads, permission changes, failed logins.
- Retention beyond ~1 year requires copying data out on a schedule.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Enable system schema (API/Terraform) | activate tables | setup |
| `system.access.audit` | audit queries | investigations |
| `system.billing.usage` | cost analysis | FinOps |
| `system.query.history` | query performance | tuning |
| `system.compute.*` | cluster utilisation | rightsizing |
| SQL alerts | notifications | anomaly detection |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| System tables — SQL-native monitoring | Need >1 year retention (archive) |
| Archive to your own tables | Storage cost matters and nobody reviews |
| Log delivery to SIEM | Org mandates a central security platform |

### 9. Common mistakes
- Querying without date filters → slow, costly scans.
- Not enabling schemas → empty/missing tables.
- Over-broad access to audit data → exposure → least privilege.
- Treating billing as exact invoice → estimate only.
- No alerts → logs unused until an incident.

### 10. 🎯 Interview kit
**30-second answer:** System tables expose audit, billing, lineage, compute and query history as read-only Delta tables in the `system` catalog, queryable with SQL across all workspaces. Enable schemas, grant carefully, filter by date and build alerts and dashboards.

**Structure a longer answer:** what's available → enabling and access → example investigations → retention and archiving → alerts.

**Likely follow-ups:** *How to find who changed a grant?* *Cost attribution?* *Retention?*

**Signals interviewers look for:** concrete audit and FinOps queries.

### 11. Check yourself
- [ ] Query the audit log for permission changes.
- [ ] Attribute cost by tag or job.
- [ ] Set up an alert on a suspicious pattern.
- [ ] Explain retention and archiving.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Audit Observability
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Auditing and Monitoring
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Audit Logging
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Exploring Table History

