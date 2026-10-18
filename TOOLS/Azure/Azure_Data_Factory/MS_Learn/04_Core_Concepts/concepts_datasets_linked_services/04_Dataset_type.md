---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_datasets_linked_services/04_Dataset_type"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Datasets in Azure Data Factory and Azure Synapse Analytics - Dataset type

[← Dataset JSON](<03_Dataset_JSON.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Datasets in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about datasets in Azure Data Factory and Azure Synapse Analytics pipelines. Datasets represent input/output data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The service supports many different types of datasets, depending on the data stores you use. You can find the list of supported data stores from [Connector overview](<../../05_Connectors_and_Data_Movement/connector_overview/_index.md>) article. Select a data store to learn how to create a linked service and a dataset for it.

For example, for a Delimited Text dataset, the dataset type is set to **DelimitedText** as shown in the following JSON sample:

```json
{
    "name": "DelimitedTextInput",
    "properties": {
        "linkedServiceName": {
            "referenceName": "AzureBlobStorage",
            "type": "LinkedServiceReference"
        },
        "annotations": [],
        "type": "DelimitedText",
        "typeProperties": {
            "location": {
                "type": "AzureBlobStorageLocation",
                "fileName": "input.log",
                "folderPath": "inputdata",
                "container": "adfgetstarted"
            },
            "columnDelimiter": ",",
            "escapeChar": "\\",
            "quoteChar": "\""
        },
        "schema": []
    }
}
```

> **Note**
> The schema value is defined using JSON syntax. For more detailed information on schema mapping and data type mapping, refer to the [Azure Data Factory Copy Activity Schema and Type Mapping](<../../05_Connectors_and_Data_Movement/copy_activity_schema_and_type_mapping/_index.md>) documentation.

## Create datasets

You can create datasets by using one of these tools or SDKs: [.NET API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>), [PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>), [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>), Azure Resource Manager Template, and Azure portal

## Current version vs. version 1 datasets

Here are some differences between datasets in Data Factory current version (and Azure Synapse), and the legacy Data Factory version 1:

- The external property isn’t supported in the current version. It's replaced by a [trigger](<../concepts_pipeline_execution_triggers/_index.md>).
- The policy and availability properties aren’t supported in the current version. The start time for a pipeline depends on [triggers](<../concepts_pipeline_execution_triggers/_index.md>).
- Scoped datasets (datasets defined in a pipeline) aren’t supported in the current version.
