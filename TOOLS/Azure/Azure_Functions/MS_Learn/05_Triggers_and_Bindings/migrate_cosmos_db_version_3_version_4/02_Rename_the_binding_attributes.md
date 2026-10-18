---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/migrate_cosmos_db_version_3_version_4/02_Rename_the_binding_attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-cosmos-db-version-3-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate function apps from Azure Cosmos DB extension version 3.x to version 4.x - Rename the binding attributes

[← Changes to item ID generation + Update the extension version](<01_Changes_to_item_ID_generation_Upda.md>) · [Rename the binding attributes →](<03_Rename_the_binding_attributes.md>) · section 2/4 of [Migrate function apps from Azure Cosmos DB extension version 3.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This article shows you how to upgrade your existing function apps using the Azure Cosmos DB extension version 3.x to be able to use version 4.x of the extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-cosmos-db-version-3-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-cosmos-db-version-3-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use the [CosmosDBTriggerAttribute](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions.CosmosDB/Trigger/CosmosDBTriggerAttribute.cs) to define the function.

The following table only includes attributes that were renamed or were removed from the version 3 extension. For a full list of attributes available in the version 4 extension, visit the [attribute reference](<../functions_bindings_cosmosdb_v2_trigger/02_Attributes.md#attributes>).

|Version 3 attribute property |Version 4 attribute property |Version 4 attribute description |
|-----------------------------|-----------------------------|--------------------------------|
|**ConnectionStringSetting** |**Connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](<../functions_bindings_cosmosdb_v2_trigger/07_Connections.md#connections>).|
|**CollectionName** |**ContainerName** | The name of the container being monitored. |
|**LeaseConnectionStringSetting** |**LeaseConnection** | (Optional) The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account that holds the lease container. <br><br> When not set, the `Connection` value is used. This parameter is automatically set when the binding is created in the portal. The connection string for the leases container must have write permissions.|
|**LeaseCollectionName** |**LeaseContainerName** | (Optional) The name of the container used to store leases. When not set, the value `leases` is used. |
|**CreateLeaseCollectionIfNotExists** |**CreateLeaseContainerIfNotExists** | (Optional) When set to `true`, the leases container is automatically created when it doesn't already exist. The default value is `false`. When using Microsoft Entra identities if you set the value to `true`, creating containers isn't [an allowed operation](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-forbidden#non-data-operations-are-not-allowed) and your Function won't be able to start.|
|**LeasesCollectionThroughput** |**LeasesContainerThroughput** | (Optional) Defines the number of Request Units to assign when the leases container is created. This setting is only used when `CreateLeaseContainerIfNotExists` is set to `true`. This parameter is automatically set when the binding is created using the portal. |
|**LeaseCollectionPrefix** |**LeaseContainerPrefix** | (Optional) When set, the value is added as a prefix to the leases created in the Lease container for this function. Using a prefix allows two separate Azure Functions to share the same Lease container by using different prefixes. |
|**UseMultipleWriteLocations** |*Removed* | This attribute is no longer needed as it's automatically detected. |
|**UseDefaultJsonSerialization** |*Removed* | This attribute is no longer needed as you can fully customize the serialization using built in support in the [Azure Cosmos DB version 3 .NET SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/migrate-dotnet-v3#customize-serialization). |
|**CheckpointInterval**|*Removed* | This attribute has been removed in the version 4 extension. |
|**CheckpointDocumentCount** |*Removed* | This attribute has been removed in the version 4 extension. |
