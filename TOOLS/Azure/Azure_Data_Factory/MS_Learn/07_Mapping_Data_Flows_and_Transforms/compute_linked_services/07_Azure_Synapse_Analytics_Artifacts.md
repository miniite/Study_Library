---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services/07_Azure_Synapse_Analytics_Artifacts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines - Azure Synapse Analytics (Artifacts) linked service

[← Azure Databricks linked service](<06_Azure_Databricks_linked_service.md>) · [Azure Function linked service →](<08_Azure_Function_linked_service.md>) · section 7/8 of [Compute environments supported by Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create an Azure Synapse Analytics (Artifacts) linked service and use it with the [Synapse Notebook Activity](<../transform_data_synapse_notebook/_index.md>) and [Synapse Spark job definition Activity](<../transform_data_synapse_spark_job_definition.md>). 

### Example

```json
{
    "name": "AzureSynapseArtifacts",
    "type": "Microsoft.DataFactory/factories/linkedservice",
    "properties": {
      "properties": {
        "a":{
          "type": "String"
        }
      },
        "annotations": [],
        "type": "AzureSynapseArtifacts",
        "typeProperties": {
            "endpoint": "@{linkedService().a}",
            "authentication": "MSI",
            "workspaceResourceId": ""
        },
        "ConnectVia":{
          "referenceName": "integrationRuntime1",
          "type": "IntegrationRuntimeReference"
        }
    }
}
```

### Properties

| **Property** | **Description** | **Required** |
| --- | --- | --- |
| name | Name of the Linked Service	 | Yes |
| description | description of the Linked Service	 | No |
| annotations | annotations of the Linked Service	 | No |
| type | The type property should be set to **AzureSynapseArtifacts** | Yes |
| endpoint | The Azure Synapse Analytics URL	 | Yes |
| authentication | The default setting is System Assigned Managed Identity | Yes |
| workspaceResourceId | workspace Resource Id	 | Yes |
| connectVia | The integration runtime to be used to connect to the data store. You can use Azure Integration Runtime. If not specified, it uses the default Azure Integration Runtime. The self-hosted integration runtime is not currently supported. | Yes |
