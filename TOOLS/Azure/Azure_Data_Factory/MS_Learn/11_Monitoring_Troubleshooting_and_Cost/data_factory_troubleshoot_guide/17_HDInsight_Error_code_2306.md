---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/17_HDInsight_Error_code_2306"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - HDInsight - Error code: 2306

[← HDInsight - Error code: 2305](<16_HDInsight_Error_code_2305.md>) · [HDInsight - Error code: 2310 →](<18_HDInsight_Error_code_2310.md>) · section 17/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `An invalid json is provided for script action '%scriptActionName;'. Error: '%message;'`

- **Cause**: The JSON provided for the script action is invalid.

- **Recommendation**: The error message should help to identify the issue. Fix the json configuration and try again.

   Check [Azure HDInsight on-demand linked service](<../../07_Mapping_Data_Flows_and_Transforms/compute_linked_services/01_HDInsight_compute_environment.md#azure-hdinsight-on-demand-linked-service>) for more information.
