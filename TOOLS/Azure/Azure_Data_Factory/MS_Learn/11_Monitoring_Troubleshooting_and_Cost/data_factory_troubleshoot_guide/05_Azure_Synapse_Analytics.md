---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/05_Azure_Synapse_Analytics"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - Azure Synapse Analytics

[← Azure Machine Learning](<04_Azure_Machine_Learning.md>) · [Common →](<06_Common.md>) · section 5/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: 3250

- **Message**: `There are not enough resources available in the workspace, details: '%errorMessage;'`

- **Cause**: Insufficient resources

- **Recommendation**: Try ending the running job(s) in the workspace, reducing the numbers of vCores requested, increasing the workspace quota or using another workspace.

### Error code: 3251

- **Message**: `There are not enough resources available in the pool, details: '%errorMessage;'`

- **Cause**: Insufficient resources

- **Recommendation**: Try ending the running job(s) in the pool, reducing the numbers of vCores requested, increasing the pool maximum size or using another pool.

### Error code: 3252

- **Message**: `There are not enough vcores available for your spark job, details: '%errorMessage;'`

- **Cause**: Insufficient virtual cores

- **Recommendation**: Try reducing the numbers of vCores requested or increasing your vCore quota. For more information, see [Apache Spark core concepts](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/apache-spark-concepts).

### Error code: 3253

- **Message**: `There are substantial concurrent MappingDataflow executions which is causing failures due to throttling under the Integration Runtime used for ActivityId: '%activityId;'.`

- **Cause**: Throttling threshold was reached.

- **Recommendation**: Retry the request after a wait period.

### Error code: 3254

- **Message**: `AzureSynapseArtifacts linked service has invalid value for property '%propertyName;'.`

- **Cause**: Bad format or missing definition of property '%propertyName;'.

- **Recommendation**: Check if the linked service has property '%propertyName;' defined with correct data.
