---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_monitoring/02_Monitoring_agents_in_Azure_Databri"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enhanced security monitoring - Monitoring agents in Azure Databricks compute plane images

[← Enhanced security monitoring overview](<01_Enhanced_security_monitoring_overv.md>) · [Management and upgrade of monitoring agents →](<03_Management_and_upgrade_of_monitori.md>) · section 2/3 of [Enhanced security monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use Databricks Enhanced security monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While enhanced security monitoring enabled, there are additional security monitoring agents, including two agents that are pre-installed in the enhanced compute plane image. You cannot disable the monitoring agents that are in the enhanced compute plane disk image.

| Monitoring agent | Location | Description | How to get output |
| --- | --- | --- | --- |
| File integrity monitoring | Enhanced compute plane image | Monitors for file integrity and security boundary violations. This monitor agent runs on the worker VM in your cluster. | Enable the audit log [system table](<../../25_Administration/system_tables/_index.md>) and review logs for [new rows](<../../25_Administration/audit_logs_05dc40/_index.md>). |
| Antivirus and malware detection | Enhanced compute plane image | Scans the filesystem for viruses daily. This monitor agent runs on the VMs in your compute resources such as clusters and pro or classic SQL warehouses. The antivirus and malware detection agent scans the entire host OS filesystem and the Databricks Runtime container filesystem. Anything outside the cluster VMs is outside of its scanning scope. | Enable the audit log [system table](<../../25_Administration/system_tables/_index.md>) and review logs for [new rows](<../../25_Administration/audit_logs_05dc40/_index.md>). |
| Vulnerability scanning | Scanning happens in representative images in the Azure Databricks environments. | Scans the container host (VM) for certain known vulnerabilities and Common Vulnerabilities and Exposures (CVEs). | Emailed to Azure Databricks workspace admins. |

To get the latest versions of monitoring agents, you can restart your clusters. If your workspace uses [automatic cluster update](<../../25_Administration/automatic_cluster_update.md>), by default clusters restart if needed during the scheduled maintenance windows. If the [compliance security profile](<../security_profile.md>) is enabled on a workspace, automatic cluster update is permanently enabled on that workspace.

### File integrity monitoring

The enhanced compute plane image includes a file integrity monitoring service that provides runtime visibility and threat detection for compute resources (cluster workers) in the classic compute plane in your workspace.

The file integrity monitor output is generated within your audit logs, which you can access with system tables. See [System tables reference](<../../25_Administration/system_tables/_index.md>). For the JSON schema for new auditable events that are specific to file integrity monitoring, see [File integrity monitoring events](<../../25_Administration/audit_logs_05dc40/_index.md>).

Important

It is your responsibility to review these logs. Databricks may, in its sole discretion, review these logs but does not make a commitment to do so. If the agent detects a malicious activity, it is your responsibility to triage these events and open a support ticket with Databricks if the resolution or remediation requires an action by Databricks. Databricks may take action on the basis of these logs, including suspending or terminating the resources, but does not make any commitment to do so.

### Antivirus and malware detection

The enhanced compute plane image includes an antivirus engine for detecting trojans, viruses, malware, and other malicious threats. The antivirus monitor scans the entire host OS filesystem and the Databricks Runtime container filesystem. Anything outside the cluster VMs is outside of its scanning scope.

The antivirus monitor output is generated within audit logs, which you can access with [system tables](<../../25_Administration/system_tables/_index.md>). For the JSON schema for new auditable events that are specific to antivirus monitoring, see [Antivirus monitoring events](<../../25_Administration/audit_logs_05dc40/_index.md>).

When a new virtual machine image is built, updated signature files are included within it.

Important

It is your responsibility to review these logs. Databricks may, in its sole discretion, review these logs but does not make a commitment to do so. If the agent detects a malicious activity, it is your responsibility to triage these events and open a support ticket with Databricks if the resolution or remediation requires an action by Databricks. Databricks may take action on the basis of these logs, including suspending or terminating the resources, but does not make any commitment to do so.

When a new AMI image is built, updated signature files are included within the new AMI image.

### Vulnerability scanning

A vulnerability monitor agent performs vulnerability scans of the container host (VM) for certain known CVEs. The scanning happens in representative images in the Azure Databricks environments. Vulnerability scan reports are emailed to all workspace admins when Azure Databricks releases new AMI disk images.

When vulnerabilities are found with this agent, Databricks tracks them against its Vulnerability Management SLA and releases an updated image when available.
