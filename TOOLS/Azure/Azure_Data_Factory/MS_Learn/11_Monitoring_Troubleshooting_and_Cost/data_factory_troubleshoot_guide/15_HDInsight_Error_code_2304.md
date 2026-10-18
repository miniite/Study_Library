---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/15_HDInsight_Error_code_2304"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - HDInsight - Error code: 2304

[← HDInsight - Error code: 2303](<14_HDInsight_Error_code_2303.md>) · [HDInsight - Error code: 2305 →](<16_HDInsight_Error_code_2305.md>) · section 15/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `MSI authentication is not supported on storages for HDI activities.`

- **Cause**: The storage linked services used in the HDInsight (HDI) linked service or HDI activity, are configured with an MSI authentication that isn't supported.

- **Recommendation**: Provide full connection strings for storage accounts used in the HDI linked service or HDI activity.
