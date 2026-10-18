---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/07_Create_and_schedule_an_Azure_Autom"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Create and schedule an Azure Automation runbook that starts and stops an Azure-SSIS IR

[← Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers by using PowerShell](<06_Prerequisites_Create_and_schedule.md>) · [Create schedules for your runbook to start and stop an Azure-SSIS IR →](<08_Create_schedules_for_your_runbook.md>) · section 7/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you learn how to create Azure Automation runbook that runs a PowerShell script to start and stop your Azure-SSIS IR on a schedule. This information is useful when you want to run additional scripts before or after starting and stopping your IR for pre-processing and post-processing.

### Create your Azure Automation account

If you don't have an Azure Automation account, create one by following the instructions in this section. For detailed steps, see [Create an Azure Automation account](https://learn.microsoft.com/en-us/azure/data-factory/../automation/quickstarts/create-azure-automation-account-portal).

As part of this process, you create an **Azure Run As** account (a service principal in Microsoft Entra ID) and assign it a **Contributor** role in your Azure subscription. Ensure that it's the same subscription that contains your data factory with the Azure-SSIS IR. Azure Automation will use this account to authenticate to Azure Resource Manager and operate on your resources.

1. Open the Microsoft Edge or Google Chrome web browser. Currently, the Data Factory UI is supported only in these browsers.
2. Sign in to the [Azure portal](https://portal.azure.com/).
3. Select **New** on the left menu, select **Monitoring + Management**, and then select **Automation**.

   ![Screenshot that shows selections for opening Azure Automation in Azure Marketplace.](<../../_media/new_automation_9829f2.png>)

4. On the **Add Automation Account** pane, do the following actions:

    1. For **Name**, enter a name for your Azure Automation account.
    2. For **Subscription**, select the subscription that has your data factory with the Azure-SSIS IR.
    3. For **Resource group**, select **Create new** to create a new resource group, or select **Use existing** to use an existing one.
    4. For **Location**, select a location for your Azure Automation account.
    5. For **Create Azure Run As account**, select **Yes**. A service principal will be created in your Microsoft Entra instance and assigned a **Contributor** role in your Azure subscription.
    6. Select **Pin to dashboard** to display the account permanently on the Azure dashboard.
    7. Select **Create**.

   ![Screenshot that shows selections for adding an Azure Automation account.](<../../_media/add_automation_account_window_ac8982.png>)

5. Monitor the deployment status of your Azure Automation account on the Azure dashboard and in notifications.

   ![Screenshot of an indicator that shows Azure Automation deployment in progress.](<../../_media/deploying_automation_a6dca6.png>)

6. Confirm that the home page of your Azure Automation account appears. It means you created the account successfully.

   ![Screenshot that shows the Azure Automation home page.](<../../_media/automation_home_page_631a5a.png>)

### Import Data Factory modules

On the left menu, in the **SHARED RESOURCES** section, select **Modules**. Verify that you have **Az.DataFactory** and **Az.Profile** in the list of modules. They're both required.

   ![Screenshot that shows a list of modules in Azure Automation.](<../../_media/automation_fix_image1_821b03.png>)

If you don't have **Az.DataFactory**:

1. Go to the [Az.DataFactory module](https://www.powershellgallery.com/packages/Az.DataFactory/) in the PowerShell Gallery.
1. Select **Deploy to Azure Automation**, select your Azure Automation account, and then select **OK**.
1. Go back to view **Modules** in the **SHARED RESOURCES** section on the left menu. Wait until **STATUS** for the **Az.DataFactory** module changes to **Available**.

    ![Screenshot that shows verification that the Data Factory module appears in the module list.](<../../_media/automation_fix_image2_06bedb.png>)

If you don't have **Az.Profile**:

1. Go to the [Az.Profile module](https://www.powershellgallery.com/packages/Az.profile/) in the PowerShell Gallery.
1. Select **Deploy to Azure Automation**, select your Azure Automation account, and then select **OK**.
1. Go back to view **Modules** in the **SHARED RESOURCES** section on the left menu. Wait until **STATUS** for the **Az.Profile** module changes to **Available**.

    ![Screenshot that shows verification that the profile module appears in the module list.](<../../_media/automation_fix_image3_befc6e.png>)

### Create your PowerShell runbook

This section provides steps for creating a PowerShell runbook. The script associated with your runbook either starts or stops the Azure-SSIS IR, based on the command that you specify for the **OPERATION** parameter.

The following steps don't provide the complete details for creating a runbook. For more information, see [Create a runbook](https://learn.microsoft.com/en-us/azure/data-factory/../automation/learn/powershell-runbook-managed-identity).

1. Switch to the **Runbooks** tab and select **+ Add a runbook** from the toolbar.

   ![Screenshot that shows the button for adding a runbook.](<../../_media/runbooks_window_583abe.png>)

2. Select **Create a new runbook**, and then do the following actions:

    1. For **Name**, enter **StartStopAzureSsisRuntime**.
    2. For **Runbook type**, select **PowerShell**.
    3. Select **Create**.

   ![Screenshot that shows details for creating a runbook.](<../../_media/add_runbook_window_b74954.png>)

3. Copy and paste the following PowerShell script into your runbook script window. Save and then publish your runbook by using the **Save** and **Publish** buttons on the toolbar.

    >**Note**
    > This example uses a system-assigned managed identity. If you're using a Run As account (service principal) or a user-assigned managed identity, refer to [Azure Automation sample scripts](https://learn.microsoft.com/en-us/azure/data-factory/../automation/migrate-run-as-accounts-managed-identity#sample-scripts) for the login part.
    >
    > Enable appropriate role-based access control (RBAC) permissions for the managed identity of this Automation account. For more information, see [Roles and permissions for Azure Data Factory](<../../04_Core_Concepts/concepts_roles_permissions.md>).

    ```powershell
    Param
    (
          [Parameter (Mandatory= $true)]
          [String] $ResourceGroupName,
    
          [Parameter (Mandatory= $true)]
          [String] $DataFactoryName,
    
          [Parameter (Mandatory= $true)]
          [String] $AzureSSISName,
    
          [Parameter (Mandatory= $true)]
          [String] $Operation
    )
    
    $ErrorActionPreference = "Stop"
    
    try
    {
        "Logging in to Azure..."
        Connect-AzAccount -Identity
    }
    catch {
        Write-Error -Message $_.Exception
        throw $_.Exception
    }
    
    if($Operation -eq "START" -or $operation -eq "start")
    {
        "##### Starting #####"
        Start-AzDataFactoryV2IntegrationRuntime -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name $AzureSSISName -Force
    }
    elseif($Operation -eq "STOP" -or $operation -eq "stop")
    {
        "##### Stopping #####"
        Stop-AzDataFactoryV2IntegrationRuntime -DataFactoryName $DataFactoryName -Name $AzureSSISName -ResourceGroupName $ResourceGroupName -Force
    }  
    "##### Completed #####"    
    ```

   ![Screenshot of the interface for editing a PowerShell runbook.](<../../_media/edit_powershell_runbook_9d5c42.png>)

4. Test your runbook by selecting the **Start** button on the toolbar.

   ![Screenshot that shows the button for starting a runbook.](<../../_media/start_runbook_button_ac3b26.png>)

5. On the **Start Runbook** pane, do the following actions:

    1. For **RESOURCEGROUPNAME**, enter the name of resource group that has your data factory with the Azure-SSIS IR.
    2. For **DATAFACTORYNAME**, enter the name of your data factory with the Azure-SSIS IR.
    3. For **AZURESSISNAME**, enter the name of the Azure-SSIS IR.
    4. For **OPERATION**, enter **START**.
    5. Select **OK**.  

   ![Screenshot of the pane for parameters in starting a runbook.](<../../_media/start_runbook_window_634044.png>)

6. On the **Job** pane, select the **Output** tile. On the **Output** pane, wait for the message **##### Completed #####** after you see **##### Starting #####**. Close the **Job** pane and get back to the **Runbook** page.

   ![Screenshot that shows the output pane.](<../../_media/start_completed_33b3b8.png>)

7. Repeat the previous two steps by using **STOP** as the value for **OPERATION**. Start your runbook again by selecting the **Start** button on the toolbar. Enter your resource group, data factory, and Azure-SSIS IR names. For **OPERATION**, enter **STOP**. On the **Output** pane, wait for the message **##### Completed #####** after you see **##### Stopping #####**. Stopping an Azure-SSIS IR does not take as long as starting it. Close the **Job** pane and get back to the **Runbook** page.

8. You can also trigger your runbook via a webhook. To create a webhook, select the **Webhooks** menu item. Or you can create the webhook on a schedule by selecting the **Schedules** menu item, as specified in the next section.
