---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/132_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-SAPODP-DependencyNotFound

[← Common error codes and messages - Error code: DF-SAPODP-NotReached](<131_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-SAPODP-NoAuthForFunctionModule →](<133_Common_error_codes_and_messages_Er.md>) · section 132/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 132/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Could not load file or assembly 'sapnco, Version=*
- **Cause**: You don't download and install SAP .NET connector on the machine of the self-hosted integration runtime.
- **Recommendation**: Follow [Set up a self-hosted integration runtime](<../../10_SAP_Knowledge_Center/sap_change_data_capture_shir_preparation.md>) to set up the self-hosted integration runtime for the SAP Change Data Capture (CDC) connector.
