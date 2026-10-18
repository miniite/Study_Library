---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/02_Networking_and_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Networking and connectivity

[← Migrate workloads to serverless compute](<01_Migrate_workloads_to_serverless_co.md>) · [Serverless environment versions →](<03_Serverless_environment_versions.md>) · section 2/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute does not support VPC peering, which is a common way to connect classic Databricks compute to data sources in your cloud account.

Instead, if you require private connectivity from serverless, you can create private endpoints from serverless [to resources in your VNet](<../../26_Security_compliance/pl_to_internal_network.md>).

If private connectivity is not possible or required, you can still protect your resources by creating a firewall around them that allows Databricks serverless traffic.

For example, to enable connectivity from serverless compute, you can add the Azure Databricks outbound IP set to the allowlist on external VPCs. Azure Databricks IPs are subject to change, so you must create automation to keep your allowlists current rather than using a one-time copy. For more details, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).

To connect to enterprise applications (such as Salesforce) or managed databases (such as MySQL), use [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).

To restrict and monitor outbound traffic from serverless compute, configure egress controls for your workspace. See [Manage network policies for serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>).
