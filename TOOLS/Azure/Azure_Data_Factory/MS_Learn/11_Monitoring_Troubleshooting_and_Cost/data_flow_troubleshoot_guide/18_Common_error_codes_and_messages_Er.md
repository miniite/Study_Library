---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/18_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-Cosmos-InvalidAccountKey

[← Common error codes and messages - Error code: DF-Cosmos-InvalidAccountConfiguration](<17_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-Cosmos-InvalidConnectionMode →](<19_Common_error_codes_and_messages_Er.md>) · section 18/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: The input authorization token can't serve the request. Check that the expected payload is built as per the protocol, and check the key being used.
- **Cause**: There's no enough permission to read/write Azure Cosmos DB data.
- **Recommendation**: Use the read-write key to access Azure Cosmos DB.
