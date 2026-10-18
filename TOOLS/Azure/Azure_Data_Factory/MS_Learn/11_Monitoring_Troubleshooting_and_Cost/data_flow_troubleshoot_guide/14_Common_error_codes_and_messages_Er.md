---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/14_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-Cosmos-DeleteDataFailed

[← Common error codes and messages - Error code: DF-Blob-InvalidCloudType](<13_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-Cosmos-FailToResetThroughput →](<15_Common_error_codes_and_messages_Er.md>) · section 14/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Failed to delete data from Azure Cosmos DB after 3 times retry.
- **Cause**: The throughput on the Azure Cosmos DB collection is small and leads to meeting throttling or row data not existing in Azure Cosmos DB.
- **Recommendation**: To solve this problem, take the following actions:
    - If the error is 404, make sure that the related row data exists in the Azure Cosmos DB collection.
    - If the error is throttling, increase the Azure Cosmos DB collection throughput or set it to the automatic scale.
    - If the error is request timed out, set 'Batch size' in the Azure Cosmos DB sink to smaller value, for example 1000.
