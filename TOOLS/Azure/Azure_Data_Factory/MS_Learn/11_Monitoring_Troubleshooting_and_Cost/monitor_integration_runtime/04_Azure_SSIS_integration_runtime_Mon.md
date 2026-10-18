---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime/04_Azure_SSIS_integration_runtime_Mon"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor an integration runtime in Azure Data Factory - Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime with Azure PowerShell

[← Azure-SSIS integration runtime](<03_Azure_SSIS_integration_runtime.md>) · [Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime in Azure portal →](<05_Azure_SSIS_integration_runtime_Mon.md>) · section 4/8 of [Monitor an integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to monitor different types of integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following Azure PowerShell cmdlet to monitor the overall/node-specific properties and statuses of Azure-SSIS IR.

```powershell
Get-AzDataFactoryV2IntegrationRuntime -DataFactoryName $DataFactoryName -Name $AzureSSISName -ResourceGroupName $ResourceGroupName -Status
```

#### Properties

The following table provides descriptions of properties returned by the above cmdlet for an Azure-SSIS IR.

| Property/Status              | Description                  |
| ---------------------------- | ---------------------------- |
| CreateTime                   | The UTC time when your Azure-SSIS IR was created. |
| Nodes                        | The allocated/available nodes of your Azure-SSIS IR with node-specific statuses (starting/available/recycling/unavailable) and actionable errors. |
| OtherErrors                  | The non-node-specific actionable errors on your Azure-SSIS IR. |
| LastOperation                | The result of last start/stop operation on your Azure-SSIS IR with actionable error(s) if it failed. |
| State                        | The overall status (initial/starting/started/stopping/stopped) of your Azure-SSIS IR. |
| Location                     | The location of your Azure-SSIS IR. |
| NodeSize                     | The size of each node in your Azure-SSIS IR. |
| NodeCount                    | The number of nodes in your Azure-SSIS IR. |
| MaxParallelExecutionsPerNode | The maximum number of parallel executions per node in your Azure-SSIS IR. |
| CatalogServerEndpoint        | The endpoint of your existing Azure SQL Database server or managed instance to host SSIS catalog (SSISDB). |
| CatalogAdminUserName         | The admin username for your existing Azure SQL Database server or managed instance. ADF uses this information to prepare and manage SSISDB on your behalf. |
| CatalogAdminPassword         | The admin password for your existing Azure SQL Database server or managed instance. |
| CatalogPricingTier           | The pricing tier for SSISDB hosted by Azure SQL Database server.  Not applicable to Azure SQL Managed Instance hosting SSISDB. |
| VNetId                       | The virtual network resource ID for your Azure-SSIS IR to join. |
| Subnet                       | The subnet name for your Azure-SSIS IR to join. |
| ID                           | The resource ID of your Azure-SSIS IR. |
| Type                         | The IR type (Managed/Self-Hosted) of your Azure-SSIS IR. |
| ResourceGroupName            | The name of your Azure Resource Group, in which your ADF and Azure-SSIS IR were created. |
| DataFactoryName              | The name of your ADF. |
| Name                         | The name of your Azure-SSIS IR. |
| Description                  | The description of your Azure-SSIS IR. |
  
#### Status (per Azure-SSIS IR node)

The following table provides possible statuses of an Azure-SSIS IR node:

| Node-specific status | Description |
| -------------------- | ----------- | 
| Starting             | This node is being prepared. |
| Available            | This node is ready for you to deploy/execute SSIS packages. |
| Recycling            | This node is being repaired/restarting. |
| Unavailable          | This node isn't ready for you to deploy/execute SSIS packages and has actionable errors/issues that you could resolve. |

#### Status (overall Azure-SSIS IR)

The following table provides possible overall statuses of an Azure-SSIS IR. The overall status in turn depends on the combined statuses of all nodes that belong to the Azure-SSIS IR. 

| Overall status | Description | 
| -------------- | ----------- | 
| Initial        | The nodes of your Azure-SSIS IR haven't been allocated/prepared. | 
| Starting       | The nodes of your Azure-SSIS IR are being allocated/prepared and billing has started. |
| Started        | The nodes of your Azure-SSIS IR have been allocated/prepared and they are ready for you to deploy/execute SSIS packages. |
| Stopping       | The nodes of your Azure-SSIS IR are being released. |
| Stopped        | The nodes of your Azure-SSIS IR have been released and billing has stopped. |
