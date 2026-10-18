---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/99_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-SAPODATA-InvalidRunMode

[← Common error codes and messages - Error code: DF-PGSQL-InvalidCredential](<98_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-SAPODATA-StageLinkedServiceMissed →](<100_Common_error_codes_and_messages_Er.md>) · section 99/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 99/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Failed to execute dataflow with invalid run mode.
- **Cause**: Possible causes are:
    1. Only the read mode `fullLoad` can be specified when `enableCdc` is false.
    1. Only the run modes `incrementalLoad` or `fullAndIncrementalLoad` can be specified when `enableCdc` is true.
    1. Only `fullLoad`, `incrementalLoad` or `fullAndIncrementalLoad` can be specified.
- **Recommendation**: Reconfigure the activity and run again. If the issue persists, contact Microsoft support for further assistance.
