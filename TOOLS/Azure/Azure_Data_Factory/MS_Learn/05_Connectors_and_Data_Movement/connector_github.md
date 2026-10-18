---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_github"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-github"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use GitHub to read Common Data Model entity references

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-github)

<!-- explainer:start -->
> **From Microsoft Learn** - Use GitHub to specify your Common Data Model entity references
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-github](https://learn.microsoft.com/en-us/azure/data-factory/connector-github); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The GitHub connector in Azure Data Factory and Synapse Analytics pipelines is only used to receive the entity reference schema for the [Common Data Model](<format_common_data_model.md>) format in mapping data flow.

## Create a linked service to GitHub using UI

Use the following steps to create a linked service to GitHub in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

   # [Azure Data Factory](#tab/data-factory)

   ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../_media/new_linked_service_dae116.png>)

   # [Azure Synapse](#tab/synapse-analytics)

   ![Screenshot of creating a new linked service with Azure Synapse UI.](<../_media/new_linked_service_synapse_0fc069.png>)
  
2. Search for GitHub and select the GitHub connector.

   ![Screenshot of the GitHub connector.](<../_media/github_connector_b11c73.png>)    

1. Configure the service details, test the connection, and create the new linked service.

   ![Screenshot of linked service configuration for GitHub.](<../_media/configure_github_linked_service_a1735e.png>)

## Linked service properties

The following properties are supported for the GitHub linked service.

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to **GitHub**. | yes
| userName | GitHub username | yes |
| password | GitHub password | yes |

## Related content

Create a [source dataset](<../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>) in mapping data flow.
