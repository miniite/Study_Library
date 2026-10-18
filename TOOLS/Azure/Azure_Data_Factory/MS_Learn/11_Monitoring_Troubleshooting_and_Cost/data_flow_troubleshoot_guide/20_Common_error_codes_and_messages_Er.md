---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/20_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-Cosmos-InvalidPartitionKey

[← Common error codes and messages - Error code: DF-Cosmos-InvalidConnectionMode](<19_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-Cosmos-InvalidPartitionKeyContent →](<21_Common_error_codes_and_messages_Er.md>) · section 20/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Partition key path cannot be empty for update and delete operations.
- **Cause**: The partition key path is empty for update and delete operations.
- **Recommendation**: Use the providing partition key in the Azure Cosmos DB sink settings.
- **Message**: Partition key is not mapped in sink for delete and update operations.
- **Cause**: An invalid partition key is provided.
- **Recommendation**: In Azure Cosmos DB sink settings, use the right partition key that is same as your container's partition key.
