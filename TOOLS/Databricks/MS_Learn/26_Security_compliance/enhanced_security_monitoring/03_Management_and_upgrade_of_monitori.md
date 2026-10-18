---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_monitoring/03_Management_and_upgrade_of_monitori"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enhanced security monitoring - Management and upgrade of monitoring agents

[← Monitoring agents in Azure Databricks compute plane images](<02_Monitoring_agents_in_Azure_Databri.md>) · [overview ↑](<_index.md>) · section 3/3 of [Enhanced security monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Databricks Enhanced security monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The additional monitoring agents that are on the disk images used for the compute resources in the classic compute plane are part of the standard Azure Databricks process for upgrading systems:

- The classic compute plane base disk image (AMI) is owned, managed, and patched by Databricks.
- Databricks delivers and applies security patches by releasing new AMI disk images. The delivery schedule depends on new functionality and the SLA for discovered vulnerabilities. Typical delivery is every two to four weeks.
- The base operating system for the compute plane is Ubuntu Advantage.
- Azure Databricks clusters and pro or classic SQL warehouses are ephemeral by default. Upon launch, clusters and pro or classic SQL warehouses use the latest available base image. Older versions that may have security vulnerabilities are unavailable for new clusters.
  - You are responsible for [restarting clusters](<../../18_Compute/clusters_manage/_index.md>) (using the UI or API) regularly to ensure they use the latest patched host VM images.

### Monitor agent termination

If a monitor agent on the worker VM is found to be not running due to crash or other termination, the system will attempt to restart the agent.

### Data retention policy for monitor agent data

Monitoring logs are sent to the audit log system table your own storage in your Azure subscription if you configured [diagnostic logs](<../../25_Administration/audit_logs_05dc40/_index.md>). Retention, ingestion, and analysis of these logs is your responsibility.

Vulnerability scanning reports and logs are retained for at least one year by Databricks.

## Enable Azure Databricks enhanced security monitoring

- Your Azure Databricks workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).

To enable enhanced security monitoring on a workspace, see [Use the Azure portal](<../enhanced_security_compliance/_index.md>).

Updates may take up to six hours to propagate to all environments and to downstream systems like billing. Workloads that are actively running continue with the settings that were active at the time of starting the cluster or other compute resource, and new settings will start applying the next time these workloads are started.
