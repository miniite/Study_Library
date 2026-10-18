---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/05_Check_denial_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Check denial logs

[← Verify network policy enforcement](<04_Verify_network_policy_enforcement.md>) · [Limitations →](<06_Limitations.md>) · section 5/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Denial logs are stored in the `system.access.outbound_network` table in Unity Catalog. These logs track when outbound network requests are denied. To access denial logs, verify the access schema is enabled on your Unity Catalog metastore. See [Enable system tables](<../../25_Administration/system_tables/_index.md>).

Use a SQL query like the one below to view denial events. If dry-run logs are enabled, the query returns both denial logs and dry-run logs, which you can distinguish using the `access_type` column. Denial logs have a **DROP** value, while dry-run logs show **DRY\_RUN\_DENIAL**.

The following example retrieves logs from the last 2 hours:

```sql
SELECT *
FROM system.access.outbound_network
WHERE event_time >= CURRENT_TIMESTAMP() - INTERVAL 2 HOUR
ORDER BY event_time DESC;
```

For dry-run mode and external AI models, the following is true:

- If your network policy has blocked access to necessary dependencies, first check the denial logs in `system.access.outbound_network`. Additionally, the build logs for your model serving container might provide helpful information about which domains were blocked.
- If the model serving container build fails, check the denial logs in `system.access.outbound_network` to determine which domains were blocked.
- Enforcement for external model access through Model Serving continues even in dry-run mode.

Note

There might be perceptible latency between the time of access and when the denial logs appear.
