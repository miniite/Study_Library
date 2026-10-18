---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/06_Determining_which_IR_to_use"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Determining which IR to use

[← Integration runtime location](<05_Integration_runtime_location.md>) · [overview ↑](<_index.md>) · section 6/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If an activity associates with more than one type of integration runtime, it resolves to one of them. The self-hosted integration runtime takes precedence over the Azure integration runtime in Azure Data Factory or Synapse workspace instances that use a managed virtual network. And the latter takes precedence over the global Azure integration runtime.

For example, one copy activity is used to copy data from source to sink. The global Azure integration runtime is associated with the linked service to source and an Azure integration runtime in an Azure Data Factory managed virtual network associates with the linked service for sink, then the result is that both source and sink linked services use the Azure integration runtime in the Azure Data Factory managed virtual network. But if a self-hosted integration runtime is associated with the linked service for source, then both source and sink linked service use the self-hosted integration runtime.

### Copy activity

The Copy activity requires both source and sink linked services to define the direction of data flow. The following logic is used to determine which integration runtime instance is used to perform the copy: 

- **Copying between two cloud data sources**: if both source and sink linked services are using Azure IR, the regional Azure IR is used if it was specified, or the location of the Azure IR is automatically determined if the autoresolve IR (default) option was chosen as described in the [Integration runtime location](#integration-runtime-location) section.
- **Copying between a cloud data source and a data source in a private network**: if either the source or sink linked service points to a self-hosted IR, the copy activity is executed on the self-hosted IR.
- **Copying between two data sources in a private network**: both the source and sink linked service must point to the same instance of the integration runtime, and that IR is used to execute the copy activity.

### Lookup and GetMetadata activity

The Lookup and GetMetadata activity is executed on the integration runtime associated to the data store linked service.

### External transformation activity

Each external transformation activity that uses an external compute engine has a target compute linked service, which points to an integration runtime. This IR instance determines the location from where that external hand-coded transformation activity is dispatched.

### Data Flow activity

Data Flow activities are executed on their associated Azure integration runtime. The data flow properties in your Azure IR determine the Spark compute used, and are fully managed by the service.

## Integration runtime in CI/CD

Integration runtimes don't change often and are similar across all stages in your CI/CD. Data Factory requires you to have the same name and type of integration runtime across all stages of CI/CD. If you want to share integration runtimes across all stages, consider using a dedicated factory just to contain the shared integration runtimes. You can then use this shared factory in all of your environments as a linked integration runtime type.

## Related content

See the following articles:

- [Create Azure integration runtime](<../create_azure_integration_runtime.md>)
- [Create self-hosted integration runtime](<../create_self_hosted_integration_runtime/_index.md>)
- [Create an Azure-SSIS integration runtime](<../create_azure_ssis_integration_runtime.md>). This article expands on the tutorial and provides instructions on using SQL Managed Instance and joining the IR to a virtual network.
