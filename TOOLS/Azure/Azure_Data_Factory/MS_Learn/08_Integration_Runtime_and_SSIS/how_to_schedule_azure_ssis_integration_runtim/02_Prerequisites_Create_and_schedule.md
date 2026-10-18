---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/02_Prerequisites_Create_and_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Create your pipelines

[← Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR](<01_Prerequisites_Create_and_schedule.md>) · [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Test run your pipelines →](<03_Prerequisites_Create_and_schedule.md>) · section 2/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the Azure Data Factory home page, select **Orchestrate**.

   ![Screenshot that shows the Orchestrate button on the Azure Data Factory home page.](<../../_media/orchestrate_button_c5e887.png>)

2. In the **Activities** toolbox, expand the **General** menu and drag a web activity onto the pipeline designer surface. On the **General** tab of the activity properties window, change the activity name to **startMyIR**. Switch to the **Settings** tab, and then do the following actions.

   > **Note**
   > For Azure-SSIS in Azure Synapse Analytics, use the corresponding Azure Synapse Analytics REST API to [get the integration runtime status](https://learn.microsoft.com/en-us/rest/api/synapse/integration-runtimes/get), [start the integration runtime](https://learn.microsoft.com/en-us/rest/api/synapse/integration-runtimes/start), and [stop the integration runtime](https://learn.microsoft.com/en-us/rest/api/synapse/integration-runtimes/stop).

   1. For **URL**, enter the following URL for the REST API that starts the Azure-SSIS IR. Replace `{subscriptionId}`, `{resourceGroupName}`, `{factoryName}`, and `{integrationRuntimeName}` with the actual values for your IR.

      `https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataFactory/factories/{factoryName}/integrationRuntimes/{integrationRuntimeName}/start?api-version=2018-06-01`

      Alternatively, you can copy and paste the resource ID of your IR from its monitoring page on the Data Factory UI or app to replace the following part of the preceding URL: `/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataFactory/factories/{factoryName}/integrationRuntimes/{integrationRuntimeName}`.

      ![Screenshot that shows selections for finding the Azure Data Factory SSIS IR resource ID.](<../../_media/adf_ssis_ir_resource_id_04e064.png>)
  
   2. For **Method**, select **POST**.
   3. For **Body**, enter `{"message":"Start my IR"}`.
   4. For **Authentication**, select **Managed Identity** to use the specified system-managed identity for your data factory. For more information, see [Managed identity for Azure Data Factory](<../../12_Security/data_factory_service_identity/_index.md>).
   5. For **Resource**, enter `https://management.azure.com/`.

      ![Screenshot that shows settings for an Azure Data Factory SSIS IR web activity schedule.](<../../_media/adf_web_activity_schedule_ssis_ir_048569.png>)
  
3. Clone the first pipeline to create a second one. Change the activity name to **stopMyIR**, and replace the following properties:

   1. For **URL**, enter the following URL for the REST API that stops the Azure-SSIS IR. Replace `{subscriptionId}`, `{resourceGroupName}`, `{factoryName}`, and `{integrationRuntimeName}` with the actual values for your IR.

      `https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataFactory/factories/{factoryName}/integrationRuntimes/{integrationRuntimeName}/stop?api-version=2018-06-01`.
   1. For **Body**, enter `{"message":"Stop my IR"}`.

4. Create a third pipeline. Drag an **Execute SSIS Package** activity from the **Activities** toolbox onto the pipeline designer surface. Then, configure the activity by following the instructions in [Run an SSIS package with the Execute SSIS Package activity in the Azure portal](<../how_to_invoke_ssis_package_ssis_activity/_index.md>).

   Chain the Execute SSIS Package activity between two web activities that start and stop your IR, similar to those web activities in the first and second pipelines.

   ![Screenshot that shows chaining a package between web activities on a pipeline designer.](<../../_media/adf_web_activity_on_demand_ssis_ir_c113e9.png>)

   Instead of manually creating the third pipeline, you can also automatically create it from a template:

   1. Select the ellipsis (**...**) next to **Pipeline** to open a dropdown menu of pipeline actions. Then select the **Pipeline from template** action.
   1. Select the **SSIS** checkbox under **Category**.
   1. Select the **Schedule ADF pipeline to start and stop Azure-SSIS IR just in time before and after running SSIS package** template.
   1. On the **Azure-SSIS Integration Runtime** dropdown menu, select your IR.
   1. Select the **Use this template** button.

   After you create your pipeline automatically, only the SSIS package is left for you to assign to the Execute SSIS Package activity.

   ![Screenshot that shows selections for creating a pipeline from a template.](<../../_media/adf_on_demand_ssis_ir_template_ca1009.png>)

5. To make the third pipeline more robust, you can ensure that the web activities to start and stop your IR are retried if there are any transient errors (for example, due to network connectivity). You can also ensure that those web activities are completed only when your IR is actually started or stopped.

   To do so, you can replace each web activity with an Until activity. The Until activity contains two web activities: one to start and stop your IR, and another to check your IR status. Let's call the Until activities *Start SSIS IR* and *Stop SSIS IR*. The *Start SSIS IR* Until activity contains *Try Start SSIS IR* and *Get SSIS IR Status* web activities. The *Stop SSIS IR* Until activity contains *Try Stop SSIS IR* and *Get SSIS IR Status* web activities.

   On the **Settings** tab of the *Start SSIS IR* Until activity, for **Expression**, enter `@equals('Started', activity('Get SSIS IR Status').output.properties.state)`. On the **Settings** tab of the *Stop SSIS IR* Until activity, for **Expression**, enter  `@equals('Stopped', activity('Get SSIS IR Status').output.properties.state)`.

   ![Screenshot that shows web activities to start and stop an SSIS IR.](<../../_media/adf_until_activity_on_demand_ssis_ir_845b19.png>)

   Within both Until activities, the *Try Start SSIS IR* and *Try Stop SSIS IR* web activities are similar to those web activities in the first and second pipelines. On the **Settings** tab for the *Get SSIS IR Status* web activities, do the following actions:

   1. For **URL**, enter the following URL for the REST API that gets the Azure-SSIS IR status. Replace `{subscriptionId}`, `{resourceGroupName}`, `{factoryName}`, and `{integrationRuntimeName}` with the actual values for your IR.
   
      `https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataFactory/factories/{factoryName}/integrationRuntimes/{integrationRuntimeName}?api-version=2018-06-01`
   1. For **Method**, select **GET**.
   1. For **Authentication**, select **Managed Identity** to use the specified system-managed identity for your data factory. For more information, see [Managed identity for Azure Data Factory](<../../12_Security/data_factory_service_identity/_index.md>).
   1. For **Resource**, enter `https://management.azure.com/`.

      ![Screenshot that shows settings for Get SSIS IR Status web activities.](<../../_media/adf_until_activity_on_demand_ssis_ir_ope_d6f08b.png>)

6. Assign the managed identity for your data factory a **Contributor** role to itself, so web activities in its pipelines can call the REST API to start and stop Azure-SSIS IRs provisioned in it:  

   1. On your Data Factory page in the Azure portal, select **Access control (IAM)**.
   1. Select **Add** > **Add role assignment** to open the **Add role assignment** page.
   1. Assign the following role. For detailed steps, see [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal).

      | Setting | Value |
      | --- | --- |
      | Role | Contributor |
      | Assign access to | User, group, or service principal |
      | Members | Your Data Factory username |

      

7. Validate your data factory and all pipeline settings by selecting **Validate all** or **Validate** on the factory or pipeline toolbar. Close **Factory Validation Output** or **Pipeline Validation Output** by selecting the double arrow (**>>**) button.  

   ![Screenshot that shows the button for validating a pipeline.](<../../_media/validate_pipeline_d192b7.png>)
