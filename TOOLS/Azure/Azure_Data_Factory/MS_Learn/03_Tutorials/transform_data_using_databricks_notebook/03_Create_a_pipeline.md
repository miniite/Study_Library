---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/transform_data_using_databricks_notebook/03_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory - Create a pipeline

[← Create linked services](<02_Create_linked_services.md>) · [Monitor the pipeline run →](<04_Monitor_the_pipeline_run.md>) · section 3/4 of [Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how you can use the Databricks Notebook Activity in an Azure data factory to run a Databricks notebook against the databricks jobs cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1.  Select the **+** (plus) button, and then select **Pipeline** on the menu.

    ![Screenshot showing buttons for creating a new pipeline.](<../../_media/databricks_notebook_activity_image_9_aebded.png>)

1.  Create a **parameter** to be used in the **Pipeline**. Later you pass this parameter to the Databricks Notebook Activity. In the empty pipeline, select the **Parameters** tab, then select **+ New** and name it as '**name**'.

    ![Screenshot showing how to create a new parameter.](<../../_media/databricks_notebook_activity_image_10_824eb3.png>)

    ![Screenshot showing how to create the name parameter.](<../../_media/databricks_notebook_activity_image_11_9baa53.png>)

1.  In the **Activities** toolbox, expand **Databricks**. Drag the **Notebook** activity from the **Activities** toolbox to the pipeline designer surface.

    ![Screenshot showing how to drag the notebook to the designer surface.](<../../_media/new_adf_pipeline_690d13.png>)

1.  In the properties for the **Databricks** **Notebook** activity window at the bottom, complete the following steps:

    1. Switch to the **Azure Databricks** tab.

    1. Select **AzureDatabricks\_LinkedService** (which you created in the previous procedure).

    1. Switch to the **Settings** tab.

    1. Browse to select a Databricks **Notebook path**. Let’s create a notebook and specify the path here. You get the Notebook Path by following the next few steps.

       1. Launch your Azure Databricks Workspace.

       1. Create a **New Folder** in Workplace and call it as **adftutorial**.

       1. [Create a new notebook](https://docs.databricks.com/notebooks/notebooks-manage.html#create-a-notebook-in-any-folder), let’s call it **mynotebook**. Right-click the **adftutorial** Folder, and select **Create.**

       1. In the newly created notebook "mynotebook'" add the following code:

           ```
           # Creating widgets for leveraging parameters, and printing the parameters

           dbutils.widgets.text("input", "","")
           y = dbutils.widgets.get("input")
           print ("Param -\'input':")
           print (y)
           ```

       1. The **Notebook Path** in this case is **/adftutorial/mynotebook**.

1.  Switch back to the **Data Factory UI authoring tool**. Navigate to **Settings** Tab under the **Notebook1** activity.

    a.  Add a **parameter** to the Notebook activity. You use the same parameter that you added earlier to the **Pipeline**.

       ![Screenshot showing how to add a parameter.](<../../_media/new_adf_parameters_a339ba.png>)

    b.  Name the parameter as **input** and provide the value as expression **\@pipeline().parameters.name**.

1.  To validate the pipeline, select the **Validate** button on the toolbar. To close the validation window, select the **Close** button.

    ![Screenshot showing how to validate the pipeline.](<../../_media/databricks_notebook_activity_image_18_cea779.png>)

1.  Select **Publish all**. The Data Factory UI publishes entities (linked services and pipeline) to the Azure Data Factory service.

    ![Screenshot showing how to publish the new data factory entities.](<../../_media/databricks_notebook_activity_image_19_307c0d.png>)

## Trigger a pipeline run

Select **Add trigger** on the toolbar, and then select **Trigger now**.

![Screenshot showing how to select the 'Trigger now' command.](<../../_media/databricks_notebook_activity_image_20_ddeae7.png>)

The **Pipeline run** dialog box asks for the **name** parameter. Use **/path/filename** as the parameter here. Select **OK**.

![Screenshot showing how to provide a value for the name parameters.](<../../_media/databricks_notebook_activity_image_21_84fa01.png>)
