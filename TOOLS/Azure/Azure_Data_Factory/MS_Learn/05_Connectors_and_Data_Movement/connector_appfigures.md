---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_appfigures"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-appfigures"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in AppFigures (Preview) using Azure Data Factory or Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-appfigures)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to transform data in AppFigures (Preview) by using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-appfigures](https://learn.microsoft.com/en-us/azure/data-factory/connector-appfigures); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Data Flow to transform data in AppFigures (Preview). To learn more, read the introductory article for [Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>) or [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

> **Important**
> This connector is currently in preview. You can try it out and give us feedback. If you want to take a dependency on preview connectors in your solution, please contact [Azure support](https://azure.microsoft.com/support/).

## Supported capabilities

This AppFigures connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Mapping data flow](<../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>) (source/-)|&#9312; |

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For a list of data stores that are supported as sources/sinks, see the [Supported data stores](<connector_overview/01_Supported_data_stores.md#supported-data-stores>) table.

## Create an AppFigures linked service using UI

Use the following steps to create an AppFigures linked service in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory U I.](<../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse U I.](<../_media/new_linked_service_synapse_28faa6.png>)

2. Search for AppFigures (Preview) and select the AppFigures (Preview) connector.

    ![Screenshot showing selecting AppFigures connector.](<../_media/appfigures_connector_2a8bec.png>)

3. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of configuration for AppFigures linked service.](<../_media/configure_appfigures_linked_service_1b801c.png>)

## Connector configuration details

The following sections provide information about properties that are used to define Data Factory and Synapse pipeline entities specific to AppFigures.

## Linked service properties

The following properties are supported for the AppFigures linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to **AppFigures**. |Yes |
| userName | Specify a user name for the AppFigures. |Yes |
| password | Specify a password for the AppFigures. Mark this field as **SecureString** to store it securely. Or, you can [reference a secret stored in Azure Key Vault](<../12_Security/store_credentials_in_key_vault.md>). |Yes |
| clientKey | Specify a client key for the AppFigures. Mark this field as **SecureString** to store it securely. Or, you can [reference a secret stored in Azure Key Vault](<../12_Security/store_credentials_in_key_vault.md>). |Yes |

**Example:**

```json
{
    "name": "AppFiguresLinkedService",
    "properties": {
        "type": "AppFigures",
        "typeProperties": {
            "userName": "<username>",
            "password": "<password>",
            "clientKey": "<client key>"
        }
    }
}
```

## Mapping data flow properties

When transforming data in mapping data flow, you can read tables from AppFigures. For more information, see the [source transformation](<../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>) in mapping data flows. You can only use an [inline dataset](<../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>) as source type.

### Source transformation

The below table lists the properties supported by AppFigures source. You can edit these properties in the **Source options** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Entity type | The type of the entity in AppFigures. | Yes  | `products`<br>`ads`<br>`sales` | *(for inline dataset only)*<br>entityType |

#### AppFigures source script examples 

When you use AppFigures as source type, the associated data flow script is:

```
source(allowSchemaDrift: true,
	validateSchema: false,
	store: 'appfigures',
	format: 'rest',
	entityType: 'products') ~> AppFiguresSource
```

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [Supported data stores](<copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
