---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/03_Restart_or_redeploy_serverless_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Restart or redeploy serverless workloads

[← Configure network policies](<02_Configure_network_policies.md>) · [Verify network policy enforcement →](<04_Verify_network_policy_enforcement.md>) · section 3/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You only need to update when switching internet access mode or when updating dry-run mode.

To determine the appropriate restart procedure, refer to the following list by product:

- **Databricks ML Serving**: Redeploy your ML serving endpoint. See [Create custom model serving endpoints](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>)
- **Pipelines**: Stop and then restart your running Lakeflow pipelines. See [Run a pipeline update](<../../07_Data_Engineering/updates/_index.md>).
- **Serverless SQL warehouse**: Stop and restart the SQL warehouse. See [Manage a SQL warehouse](<../../18_Compute/create/04_Manage_a_SQL_warehouse.md#manage-a-sql-warehouse>).
- **Lakeflow Jobs**: Network policy changes are automatically applied when a new job run is triggered or an existing job run is restarted.
- **Notebooks**:
  - If your notebook does not interact with Spark, you can terminate then reattach serverless compute to refresh the network policy.
  - If your notebook interacts with Spark, your serverless resource refreshes and automatically detects the change. Most changes will be refreshed in ten minutes, but switching internet access modes, updating dry-run mode, or changing between attached policies that have different enforcement types can take up to 24 hours. To expedite a refresh on these specific types of changes, turn off all associated notebooks and jobs.

## Declarative Automation Bundles UI dependencies

When you use restricted access mode with serverless egress control, Declarative Automation Bundles UI features require access to specific external domains. If outbound access is completely restricted, users might see errors in the workspace interface when working with Declarative Automation Bundles.

To keep Declarative Automation Bundles UI features working with restricted network policies, add these domains to the **Allowed domains** in your policy:

- github.com
- objects.githubusercontent.com
- release-assets.githubusercontent.com
- checkpoint-api.hashicorp.com
- releases.hashicorp.com
- registry.terraform.io
