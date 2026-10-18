---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/04_Set_up_a_self_hosted_integration_r"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and configure a self-hosted integration runtime - Set up a self-hosted integration runtime

[← Prerequisites](<03_Prerequisites.md>) · [Install and register a self-hosted IR from Microsoft Download Center →](<05_Install_and_register_a_self_hosted.md>) · section 4/11 of [Create and configure a self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to create a self-hosted integration runtime in Azure Data Factory and Azure Synapse Analytics, which lets pipelines access data stores in a private network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create and set up a self-hosted integration runtime, use the following procedures.

### Create a self-hosted IR via Azure PowerShell

1. You can use Azure PowerShell for this task. Here's an example:

    ```powershell
    Set-AzDataFactoryV2IntegrationRuntime -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -Name $selfHostedIntegrationRuntimeName -Type SelfHosted -Description "selfhosted IR description"
    ```
  
2. [Download](https://www.microsoft.com/download/details.aspx?id=39717) and install the self-hosted integration runtime on a local machine.

3. Retrieve the authentication key and register the self-hosted integration runtime with the key. Here's a PowerShell example:

    ```powershell

    Get-AzDataFactoryV2IntegrationRuntimeKey -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -Name $selfHostedIntegrationRuntimeName  

    ```
>**Note**
>If you're running in government cloud, review [Connect to government cloud.](https://learn.microsoft.com/en-us/azure/data-factory/../azure-government/documentation-government-get-started-connect-with-ps)

### Create a self-hosted IR via UI

Use the following steps to create a self-hosted IR using the Azure Data Factory or Azure Synapse UI.

**Azure Data Factory**

1. On the home page of the Azure Data Factory UI, select the [Manage tab](<../../13_Authoring_Deployment_and_Scenarios/author_management_hub.md>) from the leftmost pane.

   ![The home page Manage button](<../../_media/get_started_page_manage_button_3cc59a.png>)

1. Select **Integration runtimes** on the left pane, and then select **+New**.

   ![Create an integration runtime](<../../_media/manage_new_integration_runtime_5fdd0e.png>)

1. On the **Integration runtime setup** page, select **Azure, Self-Hosted**, and then select **Continue**.

1. On the following page, select **Self-Hosted** to create a Self-Hosted IR, and then select **Continue**.
   ![Create a selfhosted IR](<../../_media/new_self_hosted_integration_runtime_ebb5a3.png>)

**Azure Synapse**

1. On the home page of the Azure Synapse UI, select the Manage tab from the leftmost pane.

   ![The home page Manage button](<../../_media/get_started_page_manage_button_synapse_f9736a.png>)

1. Select **Integration runtimes** on the left pane, and then select **+New**.

   ![Create an integration runtime](<../../_media/manage_new_integration_runtime_synapse_b61bab.png>)

1. On the following page, select **Self-Hosted** to create a Self-Hosted IR, and then select **Continue**.
   ![Create a selfhosted IR](<../../_media/new_self_hosted_integration_runtime_syna_069992.png>)

---

### Configure a self-hosted IR via UI

1. Enter a name for your IR, and select **Create**.

1. On the **Integration runtime setup** page, select the link under **Option 1** to open the express setup on your computer. Or follow the steps under **Option 2** to set up manually. The following instructions are based on manual setup:

   ![Integration runtime setup](<../../_media/integration_runtime_setting_up_8ff072.png>)

    1. Copy and paste the authentication key. Select **Download and install integration runtime**.

    1. Download the self-hosted integration runtime on a local Windows machine. Run the installer.

    1. On the **Register Integration Runtime (Self-hosted)** page, paste the key you saved earlier, and select **Register**.

       ![Register the integration runtime](<../../_media/register_integration_runtime_51cdf8.png>)

    1. On the **New Integration Runtime (Self-hosted) Node** page, select **Finish**.

1. After the self-hosted integration runtime is registered successfully, you see the following window:

    ![Successful registration](<../../_media/registered_successfully_865297.png>)

### Set up a self-hosted IR on an Azure VM via an Azure Resource Manager template

You can automate self-hosted IR setup on an Azure virtual machine by using the [Create self host IR template](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.compute/vms-with-selfhost-integration-runtime). The template provides an easy way to have a fully functional self-hosted IR inside an Azure virtual network. The IR has high-availability and scalability features, as long as you set the node count to 2 or higher.

### Set up an existing self-hosted IR via local PowerShell

You can use a command line to set up or manage an existing self-hosted IR. This usage can especially help to automate the installation and registration of self-hosted IR nodes.

Dmgcmd.exe is included in the self-hosted installer. It's typically located in the C:\Program Files\Microsoft Integration Runtime\5.0\Shared\ folder. This application supports various parameters and can be invoked via a command line using batch scripts for automation.

Use the application as follows:

```powershell
dmgcmd ACTION args...
```

Here are details of the application's actions and arguments: 

|ACTION|args|Description|
|------|----|-----------|
|`-rn`,<br/>`-RegisterNewNode`|"`<AuthenticationKey>`" ["`<NodeName>`"]|Register a self-hosted integration runtime node with the specified authentication key and node name.|
|`-era`,<br/>`-EnableRemoteAccess`|"`<port>`" ["`<thumbprint>`"]|Enable remote access on the current node to set up a high-availability cluster. Or enable setting credentials directly against the self-hosted IR without going through an Azure Data Factory or Azure Synapse workspace. You do the latter by using the **New-AzDataFactoryV2LinkedServiceEncryptedCredential** cmdlet from a remote machine in the same network.|
|`-erac`,<br/>`-EnableRemoteAccessInContainer`|"`<port>`" ["`<thumbprint>`"]|Enable remote access to the current node when the node runs in a container.|
|`-dra`,<br/>`-DisableRemoteAccess`||Disable remote access to the current node. Remote access is needed for multinode setup. The **New-AzDataFactoryV2LinkedServiceEncryptedCredential** PowerShell cmdlet still works even when remote access is disabled. This behavior is true as long as the cmdlet is executed on the same machine as the self-hosted IR node.|
|`-k`,<br/>`-Key`|"`<AuthenticationKey>`"|Overwrite or update the previous authentication key. Be careful with this action. Your previous self-hosted IR node can go offline if the key is of a new integration runtime.|
|`-gbf`,<br/>`-GenerateBackupFile`|"`<filePath>`" "`<password>`"|Generate a backup file for the current node. The backup file includes the node key and data-store credentials.|
|`-ibf`,<br/>`-ImportBackupFile`|"`<filePath>`" "`<password>`"|Restore the node from a backup file.|
|`-r`,<br/>`-Restart`||Restart the self-hosted integration runtime host service.|
|`-s`,<br/>`-Start`||Start the self-hosted integration runtime host service.|
|`-t`,<br/>`-Stop`||Stop the self-hosted integration runtime host service.|
|`-sus`,<br/>`-StartUpgradeService`||Start the self-hosted integration runtime upgrade service.|
|`-tus`,<br/>`-StopUpgradeService`||Stop the self-hosted integration runtime upgrade service.|
|`-tonau`,<br/>`-TurnOnAutoUpdate`||Turn on the self-hosted integration runtime auto-update. This command is for Azure Data Factory V1 only.|
|`-toffau`,<br/>`-TurnOffAutoUpdate`||Turn off the self-hosted integration runtime auto-update. This command is for Azure Data Factory V1 only.|
|`-ssa`,<br/>`-SwitchServiceAccount`|"`<domain\user>`" ["`<password>`"]|Set DIAHostService to run as a new account. Use the empty password "" for system accounts and virtual accounts.|
|`-elma`,<br/>`-EnableLocalMachineAccess`|| Enable local machine access (localhost, private IP) on the current self-hosted IR node. In self-hosted IR High Availability scenario, the action needs to be invoked on every self-hosted IR node.|
|`-dlma`,<br/>`-DisableLocalMachineAccess`|| Disable local machine access (localhost, private IP) on the current self-hosted IR node. In self-hosted IR High Availability scenario, the action needs to be invoked on every self-hosted IR node.|
|`-DisableLocalFolderPathValidation`|| Disable security validation to enable access to file system of the local machine.|
|`-EnableLocalFolderPathValidation`||  Enable security validation to disable access to file system of the local machine. |
|`-eesp`,<br/>`-EnableExecuteSsisPackage`|| Enable SSIS package execution on self-hosted IR node.|
|`-desp`,<br/>`-DisableExecuteSsisPackage`|| Disable SSIS package execution on self-hosted IR node.|
|`-gesp`,<br/>`-GetExecuteSsisPackage`|| Get the value if ExecuteSsisPackage option is enabled on self-hosted IR node.<br/> If the returned value is true, then ExecuteSSISPackage is enabled; If the returned value is false or null, then ExecuteSSISPackage is disabled.|
