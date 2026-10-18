---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/34_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-Excel-DifferentSchemaNotSupport

[← Common error codes and messages - Error code: DF-Dynamics-TooMuchAlternateKey](<33_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-Excel-InvalidDataType →](<35_Common_error_codes_and_messages_Er.md>) · section 34/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Read excel files with different schema is not supported now.
- **Cause**: Reading excel files with different schemas is not supported now.
- **Recommendation**: Apply one of following options to solve this problem:
    - Use **ForEach** + **data flow** activity to read Excel worksheets one by one.
    - Update each worksheet schema to have the same columns manually before reading data.
