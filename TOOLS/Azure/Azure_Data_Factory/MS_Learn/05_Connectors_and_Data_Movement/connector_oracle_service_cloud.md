---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_oracle_service_cloud"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-service-cloud"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Oracle Service Cloud using Azure Data Factory or Synapse Analytics (Preview)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-service-cloud)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from Oracle Service Cloud to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-service-cloud](https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-service-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

> **Important**
> This connector is at [End of Support stage](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-plan). You're recommended to migrate to [ODBC connector](<connector_odbc/_index.md>) by installing a driver.

This article outlines how to use the Copy Activity in an Azure Data Factory or Synapse Analytics pipeline to copy data from Oracle Service Cloud. It builds on the [copy activity overview](<copy_activity_overview/_index.md>) article that presents a general overview of copy activity.

## Supported capabilities

This Oracle Service Cloud connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<copy_activity_overview/_index.md>) (source/-)|&#9312; &#9313;|
|[Lookup activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For a list of data stores that are supported as sources/sinks, see the [Supported data stores](<connector_overview/01_Supported_data_stores.md#supported-data-stores>) table.

The service provides a built-in driver to enable connectivity, therefore you don't need to manually install any driver using this connector.

## Getting started

To perform the copy activity with a pipeline, you can use one of the following tools or SDKs:

- [Copy Data tool](<../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [.NET SDK](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Python SDK](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)
- [Azure PowerShell](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [REST API](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Azure Resource Manager template](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>)

## Create a linked service to Oracle Service Cloud using UI

Use the following steps to create a linked service to Oracle Service Cloud in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Create a new linked service with Azure Data Factory UI.](<../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Create a new linked service with Azure Synapse UI.](<../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Oracle and select the Oracle Service Cloud connector.

   ![Select the Oracle Service Cloud connector.](<../_media/oracle_service_cloud_connector_0f5ebf.png>)    

1. Configure the service details, test the connection, and create the new linked service.

   ![Configure a linked service to Oracle Service Cloud.](<../_media/configure_oracle_service_cloud_linked_se_b80ce9.png>)

## Connector configuration details

The following sections provide details about properties that are used to define Data Factory entities specific to Oracle Service Cloud connector.

## Linked service properties

The following properties are supported for Oracle Service Cloud linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to: **OracleServiceCloud** | Yes |
| host | The URL of the Oracle Service Cloud instance.  | Yes |
| username | The user name that you use to access Oracle Service Cloud server.  | Yes |
| password | The password corresponding to the user name that you provided in the username key. You can choose to mark this field as a SecureString to store it securely in the service, or store password in Azure Key Vault and let the service copy activity pull from there when performing data copy - learn more from [Store credentials in Key Vault](<../12_Security/store_credentials_in_key_vault.md>). | Yes |
| useEncryptedEndpoints | Specifies whether the data source endpoints are encrypted using HTTPS. The default value is true.  | No |
| useHostVerification | Specifies whether to require the host name in the server's certificate to match the host name of the server when connecting over TLS. The default value is true.  | No |
| usePeerVerification | Specifies whether to verify the identity of the server when connecting over TLS. The default value is true.  | No |

**Example:**

```json
{
    "name": "OracleServiceCloudLinkedService",
    "properties": {
        "type": "OracleServiceCloud",
        "typeProperties": {
            "host" : "<host>",
            "username" : "<username>",
            "password": {
                 "type": "SecureString",
                 "value": "<password>"
            },
            "useEncryptedEndpoints" : true,
            "useHostVerification" : true,
            "usePeerVerification" : true,
        }
    }
}

```

## Dataset properties

For a full list of sections and properties available for defining datasets, see the [datasets](<../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. This section provides a list of properties supported by Oracle Service Cloud dataset.

To copy data from Oracle Service Cloud, set the type property of the dataset to **OracleServiceCloudObject**. The following properties are supported:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property of the dataset must be set to: **OracleServiceCloudObject** | Yes |
| tableName | Name of the table. | No (if "query" in activity source is specified) |

**Example**

```json
{
    "name": "OracleServiceCloudDataset",
    "properties": {
        "type": "OracleServiceCloudObject",
        "typeProperties": {},
        "schema": [],
        "linkedServiceName": {
            "referenceName": "<OracleServiceCloud linked service name>",
            "type": "LinkedServiceReference"
        }
    }
}

```

## Copy activity properties

For a full list of sections and properties available for defining activities, see the [Pipelines](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) article. This section provides a list of properties supported by Oracle Service Cloud source.

### Oracle Service Cloud as source

To copy data from Oracle Service Cloud, set the source type in the copy activity to **OracleServiceCloudSource**. The following properties are supported in the copy activity **source** section:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property of the copy activity source must be set to: **OracleServiceCloudSource** | Yes |
| query | Use the custom SQL query to read data. For example: `"SELECT * FROM MyTable"`. | No (if "tableName" in dataset is specified) |

**Example:**

```json
"activities":[
    {
        "name": "CopyFromOracleServiceCloud",
        "type": "Copy",
        "inputs": [
            {
                "referenceName": "<OracleServiceCloud input dataset name>",
                "type": "DatasetReference"
            }
        ],
        "outputs": [
            {
                "referenceName": "<output dataset name>",
                "type": "DatasetReference"
            }
        ],
        "typeProperties": {
            "source": {
                "type": "OracleServiceCloudSource",
                "query": "SELECT * FROM MyTable"
            },
            "sink": {
                "type": "<sink type>"
            }
        }
    }
]
```

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content
For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
