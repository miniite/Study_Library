---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_automate_azur/03_Updating_active_triggers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate continuous integration using Azure Pipelines releases - Updating active triggers

[← Get secrets from Azure Key Vault](<02_Get_secrets_from_Azure_Key_Vault.md>) · [overview ↑](<_index.md>) · section 3/3 of [Automate continuous integration using Azure Pipelines releases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to automate continuous integration in Azure Data Factory with Azure Pipelines pipelines releases.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Install the latest Azure PowerShell modules by following instructions in [How to install and configure Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell).

>**Warning**
>If you do not use latest versions of PowerShell and Data Factory module, you may run into deserialization errors while running the commands. 
>

Deployment can fail if you try to update active triggers. To update active triggers, you need to manually stop them and then restart them after the deployment. You can do this by using an Azure PowerShell task:

1.  On the **Tasks** tab of the release, add an **Azure PowerShell** task. Choose task version the latest Azure PowerShell version. 

1.  Select the subscription your factory is in.

1.  Select **Script File Path** as the script type. This requires you to save your PowerShell script in your repository. The following PowerShell script can be used to stop triggers:

    ```powershell
    $triggersADF = Get-AzDataFactoryV2Trigger -DataFactoryName $DataFactoryName -ResourceGroupName $ResourceGroupName
    
    $triggersADF | ForEach-Object { Stop-AzDataFactoryV2Trigger -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name $_.name -Force }
    ```

You can complete similar steps (with the `Start-AzDataFactoryV2Trigger` function) to restart the triggers after deployment.

The data factory team has provided a [sample pre- and post-deployment script](<../continuous_integration_delivery_sample_script.md>). 

> **Note**
> Use the [PrePostDeploymentScript.Ver2.ps1](https://github.com/Azure/Azure-DataFactory/blob/main/SamplesV2/ContinuousIntegrationAndDelivery/PrePostDeploymentScript.Ver2.ps1) if you would like to turn off/ on only the triggers that have been modified instead of turning all triggers off/ on during CI/CD.

>**Warning**
>Make sure to use **PowerShell Core** in ADO task to run the script

## Related content

- [Continuous integration and delivery overview](<../continuous_integration_delivery/_index.md>)
- [Manually promote a Resource Manager template to each environment](<../continuous_integration_delivery_manual_promot.md>)
- [Use custom parameters with a Resource Manager template](<../continuous_integration_delivery_resource_mana/_index.md>)
- [Linked Resource Manager templates](<../continuous_integration_delivery_linked_templa.md>)
- [Using a hotfix production environment](<../continuous_integration_delivery_hotfix_enviro.md>)
- [Sample pre- and post-deployment script](<../continuous_integration_delivery_sample_script.md>)
