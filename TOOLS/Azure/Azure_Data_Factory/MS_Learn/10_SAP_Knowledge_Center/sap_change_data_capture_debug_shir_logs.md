---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_debug_shir_logs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-debug-shir-logs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug issues with the SAP CDC connector by sending self-hosted integration runtime logs

**Learn page** · `troubleshooting-general` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-debug-shir-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to debug issues with the Azure Data Factory SAP CDC (change data capture) connector by sending self-hosted integration runtime logs to Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-debug-shir-logs](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-debug-shir-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

If you want Microsoft to debug Azure Data Factory issues with your SAP CDC connector, send us your self-hosted integration runtime logs, and then contact us.

## Send logs to Microsoft

1. On the computer running the self-hosted integration runtime, open Microsoft Integration Runtime Configuration Manager.

1. Select the **Diagnostics** tab. Under **Logging**, select **Send logs**.

   ![Screenshot of the Integration Runtime Configuration Manager Diagnostics tab, with Send logs highlighted.](<../_media/sap_cdc_shir_diagnostics_send_logs_f0c0e8.png>)

1. Enter or select the information that's requested, and then select **Send logs**.

## Contact Microsoft support

After you've uploaded and sent your self-hosted integration runtime logs, contact Microsoft support. In your support request, include the Report ID and Timestamp values that are shown in the confirmation:

![Screenshot of the self-hosted integration runtime's diagnostic log confirmation, with Report ID and Timestamp highlighted.](<../_media/sap_cdc_diagnostics_report_id_071242.png>)

## Related content

[SAP CDC (Change Data Capture) Connector](<../05_Connectors_and_Data_Movement/connector_sap_change_data_capture/_index.md>)
