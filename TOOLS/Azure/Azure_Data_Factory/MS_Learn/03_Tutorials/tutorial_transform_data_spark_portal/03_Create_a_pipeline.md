---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_transform_data_spark_portal/03_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in the cloud by using a Spark activity in Azure Data Factory - Create a pipeline

[← Create linked services](<02_Create_linked_services.md>) · [overview ↑](<_index.md>) · section 3/3 of [Transform data in the cloud by using a Spark activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This tutorial provides step-by-step instructions for transforming data by using a Spark activity in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select the **+** (plus) button, and then select **Pipeline** on the menu.

   ![Buttons for creating a new pipeline](<../../_media/new_pipeline_menu_a8f816.png>)
1. In the **Activities** toolbox, expand **HDInsight**. Drag the **Spark** activity from the **Activities** toolbox to the pipeline designer surface. 

   ![Dragging the Spark activity](<../../_media/drag_drop_spark_activity_57e7e4.png>)
1. In the properties for the **Spark** activity window at the bottom, complete the following steps: 

   a. Switch to the **HDI Cluster** tab.
   
   b. Select **AzureHDInsightLinkedService** (which you created in the previous procedure). 
        
   ![Specifying the HDInsight linked service](<../../_media/select_hdinsight_linked_service_1b817e.png>)
1. Switch to the **Script/Jar** tab, and complete the following steps: 

   a. For **Job Linked Service**, select **AzureBlobStorage1**.
   
   b. Select **Browse Storage**.

   ![Specifying the Spark script on the &quot;Script/Jar&quot; tab](<../../_media/specify_spark_script_4f68e3.png>)
   
   c. Browse to the **adftutorial/spark/script** folder, select **WordCount_Spark.py**, and then select **Finish**.      

1. To validate the pipeline, select the **Validate** button on the toolbar. Select the **>>** (right arrow) button to close the validation window. 
    
   ![&quot;Validate&quot; button](<../../_media/validate_button_157133.png>)
1. Select **Publish All**. The Data Factory UI publishes entities (linked services and pipeline) to the Azure Data Factory service. 
    
   ![&quot;Publish All&quot; button](<../../_media/publish_button_56104b.png>)

## Trigger a pipeline run

Select **Add Trigger** on the toolbar, and then select **Trigger Now**. 

![&quot;Trigger&quot; and &quot;Trigger Now&quot; buttons](<../../_media/trigger_now_menu_708860.png>)

## Monitor the pipeline run

1. Switch to the **Monitor** tab. Confirm that you see a pipeline run. It takes approximately 20 minutes to create a Spark cluster. 
   
1. Select **Refresh** periodically to check the status of the pipeline run. 

   ![Tab for monitoring pipeline runs, with &quot;Refresh&quot; button](<../../_media/monitor_tab_54d012.png>)

1. To see activity runs associated with the pipeline run, select **View Activity Runs** in the **Actions** column.

   ![Pipeline run status](<../../_media/pipeline_run_succeeded_4c7f78.png>) 

   You can switch back to the pipeline runs view by selecting the **All Pipeline Runs** link at the top.

   ![&quot;Activity Runs&quot; view](<../../_media/activity_runs_fb779e.png>)

## Verify the output

Verify that the output file is created in the spark/otuputfiles/wordcount folder of the adftutorial container. 

![Location of the output file](<../../_media/verity_output_b53b16.png>)

The file should have each word from the input text file and the number of times the word appeared in the file. For example: 

```
(u'This', 1)
(u'a', 1)
(u'is', 1)
(u'test', 1)
(u'file', 1)
```

## Related content

The pipeline in this sample transforms data by using a Spark activity and an on-demand HDInsight linked service. You learned how to: 

> [!div class="checklist"]
> * Create a data factory. 
> * Create a pipeline that uses a Spark activity.
> * Trigger a pipeline run.
> * Monitor the pipeline run.

To learn how to transform data by running a Hive script on an Azure HDInsight cluster that's in a virtual network, advance to the next tutorial: 

> [!div class="nextstepaction"]
> [Tutorial: Transform data using Hive in Azure Virtual Network](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-hive-virtual-network-portal).
