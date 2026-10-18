---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_guide/148_Common_error_codes_and_messages_Er"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot mapping data flows in Azure Data Factory (ADF) - Common error codes and messages - Error code: DF-SQLDW-InvalidConfiguration

[← Common error codes and messages - Error code: DF-SQLDW-InvalidBlobStagingConfiguration](<147_Common_error_codes_and_messages_Er.md>) · [Common error codes and messages - Error code: DF-SQLDW-InvalidGen2StagingConfiguration →](<149_Common_error_codes_and_messages_Er.md>) · section 148/179 of [Troubleshoot mapping data flows in Azure Data Factory (ADF)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 148/179)** - Learn how to troubleshoot data flow problems in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: ADLS Gen2 storage staging properties should be specified. Either one of key or tenant/spnId/spnCredential/spnCredentialType or miServiceUri/miServiceToken is required.
- **Cause**: Invalid ADLS Gen2 staging properties are provided.
- **Recommendation**: Update ADLS Gen2 storage staging settings to have one of **key** or **tenant/spnId/spnCredential/spnCredentialType** or **miServiceUri/miServiceToken**.
