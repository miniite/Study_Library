---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance

**Learn page, split into 6 sections** · `troubleshooting-general` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to troubleshoot copy activity performance issue in Azure Data Factory. 

After you run a copy activity, you can collect the run result and performance statistics in [copy activity monitoring](<../copy_activity_monitoring/_index.md>) view. The following image shows an example.

![Monitor copy activity run details](<../../_media/monitor_copy_activity_run_details_2a6d71.png>)

## Sections (read in order)

1. [Performance tuning tips](<01_Performance_tuning_tips.md>)
2. [Understand copy activity execution details](<02_Understand_copy_activity_execution.md>)
3. [Troubleshoot copy activity on Azure IR](<03_Troubleshoot_copy_activity_on_Azur.md>)
4. [Troubleshoot copy activity on Self-hosted IR](<04_Troubleshoot_copy_activity_on_Self.md>)
5. [Connector and IR performance](<05_Connector_and_IR_performance.md>)
6. [Other references](<06_Other_references.md>)
