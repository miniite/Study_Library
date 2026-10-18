---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/04_Logging_and_monitoring"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Logging and monitoring

[← Data protection](<03_Data_protection.md>) · [Compliance and governance →](<05_Compliance_and_governance.md>) · section 4/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Comprehensive logging and monitoring help you detect anomalous activity, investigate incidents, and demonstrate compliance for your data integration workloads.

- **Send diagnostic logs to a Log Analytics workspace**: Configure diagnostic settings to route pipeline, activity, and trigger run logs to a Log Analytics workspace for retention and analysis. Choose Resource-specific mode so that logs flow into the `ADFPipelineRun`, `ADFActivityRun`, and `ADFTriggerRun` tables rather than the shared `AzureDiagnostics` table. For more information, see [Configure diagnostic settings and a workspace](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_configure_diagnostics.md>).
- **Capture SSIS integration runtime operational logs**: For Azure-SSIS integration runtimes, enable the `SSISIntegrationRuntimeLogs` and SSIS package execution log categories to record package events and execution statistics for auditing. For more information, see [Monitor SSIS operations with Azure Monitor](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_ssis.md>).
- **Alert on failures and anomalies**: Create Azure Monitor alerts on Data Factory metrics and log queries—such as failed pipeline or activity runs—so operators are notified of conditions that can indicate misconfiguration or malicious activity. For more information, see [Monitor Azure Data Factory](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_data_factory.md>).
