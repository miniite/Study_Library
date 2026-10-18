---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/73_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-Executor-UserError

[← Common error codes and messages - Error code: DF-Executor-UnreachableStorageAccount](<72_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-Executor-DSLParseError →](<74_Common_error_codes_and_messages_Er.md>) · section 73/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 73/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: Job Failed due to reason: GetjobStatus, Job Failed - com.microsoft.dataflow.issues: DF-MICROSOFT365-CONSENTPENDING 
- **Cause**: Privileged access approval is needed to copy data. It's a user configuration issue.
- **Recommendation**: Ask the tenant admin to approve  your **Data Access Request** in Office365 in privileged access management (PAM) module.
