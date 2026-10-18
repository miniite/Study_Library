---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime

**Learn page, split into 18 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics ![](<../../_media/yes_a05e1c.png>)Microsoft Purview

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article explores common troubleshooting methods for self-hosted integration runtime (IR) in Azure Data Factory and Synapse workspaces.

## Sections (read in order)

1. [Gather self-hosted IR logs](<01_Gather_self_hosted_IR_logs.md>)
2. [Self-hosted IR general failure or error - Out of memory issue](<02_Self_hosted_IR_general_failure_or.md>)
3. [Self-hosted IR general failure or error - Concurrent jobs limit issue](<03_Self_hosted_IR_general_failure_or.md>)
4. [Self-hosted IR general failure or error - Self-hosted IR high availability (HA) SSL certificate issue](<04_Self_hosted_IR_general_failure_or.md>)
5. [Self-hosted IR general failure or error - Self-hosted IR could not load file or assembly](<05_Self_hosted_IR_general_failure_or.md>)
6. [Self-hosted IR general failure or error - Self-hosted integration runtime Authentication Key is missing](<06_Self_hosted_IR_general_failure_or.md>)
7. [Self-hosted IR general failure or error - Can't use self-hosted IR to bridge two on-premises datastores](<07_Self_hosted_IR_general_failure_or.md>)
8. [Self-hosted IR general failure or error - Credential sync issue causes credential loss from HA](<08_Self_hosted_IR_general_failure_or.md>)
9. [Self-hosted IR general failure or error - Can't choose the certificate because the private key is missing](<09_Self_hosted_IR_general_failure_or.md>)
10. [Self-hosted IR general failure or error - Self-hosted integration runtime nodes out of the sync issue](<10_Self_hosted_IR_general_failure_or.md>)
11. [Self-hosted IR general failure or error - UserErrorJreNotFound error message when you run a copy activity to Azure](<11_Self_hosted_IR_general_failure_or.md>)
12. [Self-hosted IR setup](<12_Self_hosted_IR_setup.md>)
13. [Self-hosted IR connectivity issues - Self-hosted integration runtime can't connect to the cloud service](<13_Self_hosted_IR_connectivity_issues.md>)
14. [Self-hosted IR connectivity issues - Error message: Self-hosted integration runtime node/logical self-hosted IR is in Inactive/ "Running (Limited)" state](<14_Self_hosted_IR_connectivity_issues.md>)
15. [Self-hosted IR connectivity issues - Connectivity issue between the self-hosted IR and your data factory or Azure Synapse instance or the self-hosted IR and the data source or sink](<15_Self_hosted_IR_connectivity_issues.md>)
16. [Self-hosted IR connectivity issues - Analyze the Netmon trace](<16_Self_hosted_IR_connectivity_issues.md>)
17. [Self-hosted IR connectivity issues - Couldn't establish a trust relationship for the SSL/TLS secure channel](<17_Self_hosted_IR_connectivity_issues.md>)
18. [Related content](<18_Related_content.md>)
