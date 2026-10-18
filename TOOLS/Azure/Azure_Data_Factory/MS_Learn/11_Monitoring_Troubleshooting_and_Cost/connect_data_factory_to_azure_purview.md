---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connect_data_factory_to_azure_purview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connect-data-factory-to-azure-purview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Data Factory to Microsoft Purview

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connect-data-factory-to-azure-purview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to connect a Data Factory to Microsoft Purview
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connect-data-factory-to-azure-purview](https://learn.microsoft.com/en-us/azure/data-factory/connect-data-factory-to-azure-purview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

[Microsoft Purview](https://learn.microsoft.com/en-us/azure/data-factory/../purview/overview) is a unified data governance service that helps you manage and govern your on-premises, multicloud, and software-as-a-service (SaaS) data. You can connect your data factory to Microsoft Purview. That connection allows you to use Microsoft Purview for capturing lineage data, and to discover and explore Microsoft Purview assets.

## Connect Data Factory to Microsoft Purview

You have two options to connect data factory to Microsoft Purview:

- [Connect to Microsoft Purview account in Data Factory](#connect-to-microsoft-purview-account-in-data-factory) - users can search/browse the Microsoft Purview Data Catalog for data sources that are registered in Microsoft Purview without leaving Data Factory.
- [Register Data Factory in Microsoft Purview](#register-data-factory-in-microsoft-purview) - allows Microsoft Purview to track data lineage and ingest data sources from Azure Data Factory.

### Connect to Microsoft Purview account in Data Factory

You need to have **Owner** or **Contributor** role on your data factory to connect to a Microsoft Purview account. Your data factory needs to have system assigned managed identity enabled.

To establish the connection on Data Factory authoring UI:

1. In the ADF authoring UI, go to **Manage** -> **Microsoft Purview**, and select **Connect to a Microsoft Purview account**. 

    ![Screenshot for registering a Microsoft Purview account.](<../_media/register_purview_account_82f70a.png>)

2. Choose **From Azure subscription** or **Enter manually**. **From Azure subscription**, you can select the account that you have access to.

3. Once connected, you can see the name of the Microsoft Purview account in the tab **Microsoft Purview account**.

If your Microsoft Purview account is protected by firewall, create the managed private endpoints for Microsoft Purview. Learn more about how to let Data Factory [access a secured Microsoft Purview account](https://learn.microsoft.com/en-us/azure/data-factory/how-to-access-secured-purview-account). You can either do it during the initial connection or edit an existing connection later.

The Microsoft Purview connection information is stored in the data factory resource like the following. To establish the connection programmatically, you can update the data factory and add the `purviewConfiguration` settings. When you want to push lineage from SSIS activities, also add `catalogUri` tag additionally.

```json
{
    "name": "ContosoDataFactory",
    "type": "Microsoft.DataFactory/factories",
    "location": "<region>",
    "properties": {
        ...
        "purviewConfiguration": {
            "purviewResourceId": "/subscriptions/<subscriptionId>/resourceGroups/<resourceGroupname>/providers/Microsoft.Purview/accounts/<PurviewAccountName>"
        }
    },
    ...
    "identity": {...},
    "tags": {
        "catalogUri": "<PurviewAccountName>.purview.azure.com/catalog //Note: used for SSIS lineage only"
    }
}
```

### Register Data Factory in Microsoft Purview

For how to register Data Factory in Microsoft Purview, see [How to connect Azure Data Factory and Microsoft Purview](https://learn.microsoft.com/en-us/azure/data-factory/../purview/how-to-link-azure-data-factory).

## Set up authentication

Data factory's managed identity is used to authenticate lineage push operations from data factory to Microsoft Purview. 

Grant the data factory's managed identity **Data Curator** role on your Microsoft Purview **root collection**. Learn more about [Access control in Microsoft Purview](https://learn.microsoft.com/en-us/azure/data-factory/../purview/catalog-permissions) and [Add roles and restrict access through collections](https://learn.microsoft.com/en-us/azure/data-factory/../purview/how-to-create-and-manage-collections#add-roles-and-restrict-access-through-collections).

When connecting data factory to Microsoft Purview on authoring UI, ADF tries to add such role assignment automatically. If you have **Collection admins** role on the Microsoft Purview root collection and have access to Microsoft Purview account from your network, this operation is done successfully.

## Monitor Microsoft Purview connection

Once you connect the data factory to a Microsoft Purview account, you see the following page with details on the enabled integration capabilities.

![Screenshot for monitoring the integration status between Azure Data Factory and Microsoft Purview.](<../_media/monitor_purview_connection_status_2e3162.png>)

For **Data Lineage - Pipeline**, you might see one of below status:

- **Connected**: The data factory is successfully connected to the Microsoft Purview account. Note this indicates data factory is associated with a Microsoft Purview account and has permission to push lineage to it. If your Microsoft Purview account is protected by firewall, you also need to make sure the integration runtime used to execute the activities and conduct lineage push can reach the Microsoft Purview account. Learn more from [Access a secured Microsoft Purview account from Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-access-secured-purview-account).
- **Disconnected**: The data factory cannot push lineage to Microsoft Purview because Microsoft Purview Data Curator role is not granted to data factory's managed identity. To fix this issue, go to your Microsoft Purview account to check the role assignments, and manually grant the role as needed. Learn more from [Set up authentication](#set-up-authentication) section.
- **Unknown**: Data Factory cannot check the status. Possible reasons are:

    - Cannot reach the Microsoft Purview account from your current network because the account is protected by firewall. You can launch the ADF UI from a private network that has connectivity to your Microsoft Purview account instead.
    - You don't have permission to check role assignments on the Microsoft Purview account. You can contact the Microsoft Purview account admin to check the role assignments for you. Learn about the needed Microsoft Purview role from [Set up authentication](#set-up-authentication) section.

## Report lineage data to Microsoft Purview

Once you connect the data factory to a Microsoft Purview account, when you execute pipelines, Data Factory push lineage information to the Microsoft Purview account. For detailed supported capabilities, see [Supported Azure Data Factory activities](https://learn.microsoft.com/en-us/azure/data-factory/../purview/how-to-link-azure-data-factory#supported-azure-data-factory-activities). For an end to end walkthrough, refer to [Tutorial: Push Data Factory lineage data to Microsoft Purview](<../03_Tutorials/tutorial_push_lineage_to_purview.md>).

## Discover and explore data using Microsoft Purview

Once you connect the data factory to a Microsoft Purview account, you can use the search bar at the top center of Data Factory authoring UI to search for data and perform actions. Learn more from [Discover and explore data in ADF using Microsoft Purview](<how_to_discover_explore_purview_data.md>).

## Related content

[Tutorial: Push Data Factory lineage data to Microsoft Purview](<../03_Tutorials/tutorial_push_lineage_to_purview.md>)

[Discover and explore data in ADF using Microsoft Purview](<how_to_discover_explore_purview_data.md>)

[Access a secured Microsoft Purview account](https://learn.microsoft.com/en-us/azure/data-factory/how-to-access-secured-purview-account)
