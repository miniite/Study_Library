---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow/03_Create_an_Azure_Storage_linked_ser"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branching and chaining activities in a Data Factory pipeline - Create an Azure Storage linked service

[← Create Visual Studio project](<02_Create_Visual_Studio_project.md>) · [Create datasets →](<04_Create_datasets.md>) · section 3/11 of [Branching and chaining activities in a Data Factory pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to control flow of data in Azure Data Factory by branching and chaining activities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Add a `StorageLinkedServiceDefinition` method to your *Program.cs* file:

   ```csharp
   static LinkedServiceResource StorageLinkedServiceDefinition(DataFactoryManagementClient client)
   {
      Console.WriteLine("Creating linked service " + storageLinkedServiceName + "...");
      AzureStorageLinkedService storageLinkedService = new AzureStorageLinkedService
      {
          ConnectionString = new SecureString("DefaultEndpointsProtocol=https;AccountName=" + storageAccount + ";AccountKey=" + storageKey)
      };
      Console.WriteLine(SafeJsonConvert.SerializeObject(storageLinkedService, client.SerializationSettings));
      LinkedServiceResource linkedService = new LinkedServiceResource(storageLinkedService, name:storageLinkedServiceName);
      return linkedService;
   }
   ```

1. Add the following line to the `Main` method that creates an Azure Storage linked service:

   ```csharp
   client.LinkedServices.CreateOrUpdate(resourceGroup, dataFactoryName, storageLinkedServiceName, StorageLinkedServiceDefinition(client));
   ```

For more information about supported properties and details, see [Linked service properties](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>).
