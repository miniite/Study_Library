---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_ingress_workspace/02_Check_denial_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace context-based ingress policies - Check denial logs

[← Requirements](<01_Requirements.md>) · [overview ↑](<_index.md>) · section 2/2 of [Manage workspace context-based ingress policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Create workspace-level context-based ingress policies and attach them to Databricks workspaces to control public, private, and cross-workspace access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Denial logs are stored in the `system.access.inbound_network` table in Unity Catalog. To access denial logs, verify the access schema is enabled on your Unity Catalog metastore. See [Enable system tables](<../../25_Administration/system_tables/_index.md>). For the fields captured in each entry, see [Auditing](<../context_based_ingress/03_Context_based_ingress_control_core.md#auditing>).

Use a SQL query like the following example to view denial events. If dry-run logs are enabled, the query returns both denial logs and dry-run logs, which you can distinguish using the `access_type` column. Denial logs have a **DROP** value, while dry-run logs show **DRY\_RUN\_DENIAL**.

The following example retrieves logs from the last 2 hours:

```sql
SELECT *
FROM system.access.inbound_network
WHERE event_time >= CURRENT_TIMESTAMP() - INTERVAL 2 HOUR
ORDER BY event_time DESC;
```

Note

Logs might not appear immediately. There might be a delay of several minutes between the time of access and when the denial logs appear.

## Limitations

Note

Context-based ingress control is not available in the Azure West India region, Azure Government, or Azure China regions. Use [IP access lists](<../ip_access_list.md>) instead.

## Additional resources

- [Context-based ingress control](<../context_based_ingress/_index.md>)
- [Cross-workspace access](<../cross_workspace_access.md>)
- [What is serverless egress control?](<../network_policies.md>)

- [Manage account context-based ingress policies](<../manage_ingress_account.md>)
