---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance/03_Copy_performance_optimization_feat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity performance and scalability guide - Copy performance optimization features

[← Performance tuning steps](<02_Performance_tuning_steps.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy activity performance and scalability guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about key factors that affect the performance of data movement in Azure Data Factory and Azure Synapse Analytics pipelines when you use the copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The service provides the following performance optimization features:

* [Data Integration Units](#data-integration-units)
* [Self-hosted integration runtime scalability](#self-hosted-integration-runtime-scalability)
* [Parallel copy](#parallel-copy)
* [Staged copy](#staged-copy)

### <a id="data-integration-units"></a>Data Integration Units

A Data Integration Unit (DIU) is a measure that represents the power of a single unit in Azure Data Factory and Synapse pipelines. Power is a combination of CPU, memory, and network resource allocation. DIU only applies to [Azure integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime.md#azure-integration-runtime>). DIU doesn't apply to [self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime.md#self-hosted-integration-runtime>). [Learn more here](<../copy_activity_performance_features/_index.md>).

### Self-hosted integration runtime scalability

You might want to host an increasing concurrent workload. Or you might want to achieve higher performance in your present workload level. You can enhance the scale of processing by the following approaches:

* You can scale _up_ the self-hosted IR, by increasing the number of [concurrent jobs](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#scale-up>) that can run on a node.  
Scale up works only if the processor and memory of the node are being less than fully utilized.
* You can scale _out_ the self-hosted IR, by adding more nodes (machines).

For more information, see:

* [Copy activity performance optimization features: Self-hosted integration runtime scalability](<../copy_activity_performance_features/02_Self_hosted_integration_runtime_sc.md#self-hosted-integration-runtime-scalability>)
* [Create and configure a self-hosted integration runtime: Scale considerations](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#scale-considerations>)

### Parallel copy

You can set the `parallelCopies` property to indicate the parallelism you want the copy activity to use. Think of this property as the maximum number of threads within the copy activity. The threads operate in parallel. The threads either read from your source, or write to your sink data stores. [Learn more](<../copy_activity_performance_features/03_Parallel_copy.md#parallel-copy>).

### Staged copy

A data copy operation can send the data _directly_ to the sink data store. Alternatively, you can choose to use Blob storage as an _interim staging_ store. [Learn more](<../copy_activity_performance_features/04_Staged_copy.md#staged-copy>).

## Related content

See the other copy activity articles:

* [Copy activity overview](<../copy_activity_overview/_index.md>)
* [Troubleshoot copy activity performance](<../copy_activity_performance_troubleshooting/_index.md>)
* [Copy activity performance optimization features](<../copy_activity_performance_features/_index.md>)
* [Use Azure Data Factory to migrate data from your data lake or data warehouse to Azure](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_overview.md>)
* [Migrate data from Amazon S3 to Azure Storage](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_s3_azure_storage/_index.md>)
