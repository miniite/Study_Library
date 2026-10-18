---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/31_HDInsight_Error_code_2348"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - HDInsight - Error code: 2348

[← HDInsight - Error code: 2347](<30_HDInsight_Error_code_2347.md>) · [HDInsight - Error code: 2350 →](<32_HDInsight_Error_code_2350.md>) · section 31/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `The main storage has not been initialized. Please check the properties of the storage linked service in the HDI linked service.`

- **Cause**: The storage linked service properties are not set correctly.

- **Recommendation**: Only full connection strings are supported in the main storage linked service for HDI activities. Verify that you are not using MSI authorizations or applications.
