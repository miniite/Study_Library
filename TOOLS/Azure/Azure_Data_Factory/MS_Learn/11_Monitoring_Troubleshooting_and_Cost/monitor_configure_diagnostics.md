---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_configure_diagnostics"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-configure-diagnostics"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure diagnostic settings and a workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/monitor-configure-diagnostics)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure diagnostic settings and a Log Analytics workspace to monitor Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-configure-diagnostics](https://learn.microsoft.com/en-us/azure/data-factory/monitor-configure-diagnostics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create or add diagnostic settings for your data factory.

1. In the Azure portal, navigate to your data factory and select **Diagnostics** on the left navigation pane to see the diagnostics settings.  If there are existing settings on the data factory, you see a list of settings already configured. Select **Add diagnostic setting**.

   ![Screenshot that shows adding a diagnostic setting if settings exist.](<../_media/add_diagnostic_setting_bde2ef.png>)

1. Give your setting a name, select **Send to Log Analytics**, and then select a workspace from **Log Analytics workspace**.

   - In _Azure-Diagnostics_ mode, diagnostic logs flow into the _AzureDiagnostics_ table.
   - In _Resource-Specific_ mode, diagnostic logs from Azure Data Factory flow into the following tables:
     - _ADFActivityRun_
     - _ADFPipelineRun_
     - _ADFTriggerRun_
     - _ADFSSISIntegrationRuntimeLogs_
     - _ADFSSISPackageEventMessageContext_
     - _ADFSSISPackageEventMessages_
     - _ADFSSISPackageExecutableStatistics_
     - _ADFSSISPackageExecutionComponentPhases_
     - _ADFSSISPackageExecutionDataStatistics_

     You can select various logs relevant to your workloads to send to Log Analytics tables. For example:
     - If you don't use SQL Server Integration Services (SSIS) at all, you don't need to select any SSIS logs.
     - If you want to log SSIS integration runtime (IR) start, stop, or maintenance operations, select SSIS IR logs.
     - If you invoke SSIS package executions via T-SQL on SQL Server Management Studio, SQL Server Agent, or other designated tools, select SSIS package logs.
     - If you invoke SSIS package executions via Execute SSIS Package activities in Data Factory pipelines, select all logs.

   - If you select _AllMetrics_, various Data Factory metrics are made available for you to monitor or raise alerts on. These metrics include the metrics for Data Factory activity, pipeline, and trigger runs, and for SSIS IR operations and SSIS package executions.

   ![Screenshot that shows naming your settings and selecting a Log Analytics workspace.](<../_media/monitor_oms_image2_c13505.png>)

    > **Note**
    > Because an Azure log table can't have more than 500 columns, we *highly recommend* that you select _Resource-Specific mode_. For more information, see [Azure diagnostics logs reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azurediagnostics).

1. Select **Save**.

After a few moments, the new setting appears in your list of settings for this data factory. Diagnostic logs are streamed to that workspace as soon as new event data is generated. Up to 15 minutes might elapse between when an event is emitted and when it appears in Log Analytics.

## Related content

[Set up diagnostics logs via the Azure Monitor REST API](<monitor_logs_rest/_index.md>)
