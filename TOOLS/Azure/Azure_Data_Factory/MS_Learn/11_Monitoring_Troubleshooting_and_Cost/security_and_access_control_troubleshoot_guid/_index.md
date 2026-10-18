---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/security_and_access_control_troubleshoot_guid"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues

**Learn page, split into 8 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot security and access control issues in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article explores common troubleshooting methods for security and access control in Azure Data Factory and Synapse Analytics pipelines.

## Sections (read in order)

1. [Common errors and messages - Connectivity issue in the copy activity of the cloud datastore](<01_Common_errors_and_messages_Connect.md>)
2. [Common errors and messages - Deleted or rejected private end point still shows Approved in ADF](<02_Common_errors_and_messages_Deleted.md>)
3. [Common errors and messages - Invalid or empty authentication key issue after public network access is disabled](<03_Common_errors_and_messages_Invalid.md>)
4. [Common errors and messages - Unable to register IR authentication key on Self-hosted VMs due to private link](<04_Common_errors_and_messages_Unable.md>)
5. [Common errors and messages - Service private DNS zone overrides Azure Resource Manager DNS resolution causing 'Not found' error](<05_Common_errors_and_messages_Service.md>)
6. [Common errors and messages - Connection error in public endpoint](<06_Common_errors_and_messages_Connect.md>)
7. [Common errors and messages - Internal error while trying to Delete a data factory or Synapse workspace with Customer Managed Key (CMK) and User Assigned Managed Identity (UA-MI)](<07_Common_errors_and_messages_Interna.md>)
8. [Sharing Self-hosted Integration Runtime](<08_Sharing_Self_hosted_Integration_Ru.md>)
