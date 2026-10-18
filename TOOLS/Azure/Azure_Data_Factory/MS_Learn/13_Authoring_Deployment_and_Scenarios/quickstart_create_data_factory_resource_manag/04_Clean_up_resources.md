---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/04_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using ARM template - Clean up resources

[← Review deployed resources](<03_Review_deployed_resources.md>) · [overview ↑](<_index.md>) · section 4/4 of [Quickstart: Create an Azure Data Factory using ARM template](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create a sample Azure Data Factory pipeline using an Azure Resource Manager template (ARM template).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can clean up the resources that you created in the Quickstart in two ways. You can [delete the Azure resource group](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/delete-resource-group), which includes all the resources in the resource group. If you want to keep the other resources intact, delete only the data factory you created in this tutorial.

Deleting a resource group deletes all resources including data factories in it. Run the following command to delete the entire resource group:

```azurepowershell-interactive
Remove-AzResourceGroup -ResourceGroupName $resourcegroupname
```

If you want to delete just the data factory, and not the entire resource group, run the following command:

```azurepowershell-interactive
Remove-AzDataFactoryV2 -Name $dataFactoryName -ResourceGroupName $resourceGroupName
```

## Related content

In this quickstart, you created an Azure Data Factory using an ARM template and validated the deployment. To learn more about Azure Data Factory and Azure Resource Manager, continue on to the articles below.

- [Azure Data Factory documentation](https://learn.microsoft.com/en-us/azure/data-factory/index.yml)
- Learn more about [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview)
- Get other [Azure Data Factory ARM templates](https://azure.microsoft.com/resources/templates/?resourceType=Microsoft.Datafactory&pageNumber=1&sort=Popular)
