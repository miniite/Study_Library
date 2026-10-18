---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_transform_data_spark_portal/02_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in the cloud by using a Spark activity in Azure Data Factory - Create linked services

[← Prerequisites](<01_Prerequisites.md>) · [Create a pipeline →](<03_Create_a_pipeline.md>) · section 2/3 of [Transform data in the cloud by using a Spark activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - This tutorial provides step-by-step instructions for transforming data by using a Spark activity in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-transform-data-spark-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You author two linked services in this section: 
    
- An **Azure Storage linked service** that links an Azure storage account to the data factory. This storage is used by the on-demand HDInsight cluster. It also contains the Spark script to be run. 
- An **on-demand HDInsight linked service**. Azure Data Factory automatically creates an HDInsight cluster and runs the Spark program. It then deletes the HDInsight cluster after the cluster is idle for a preconfigured time. 

### Create an Azure Storage linked service

1. On the home page, switch to the **Manage** tab in the left panel. 

   ![Screenshot that shows the Manage tab.](<../../_media/get_started_page_manage_button_3cc59a.png>)

1. Select **Connections** at the bottom of the window, and then select **+ New**. 

   ![Buttons for creating a new connection](<../../_media/new_connection_1e7c07.png>)
1. In the **New Linked Service** window, select **Data Store** > **Azure Blob Storage**, and then select **Continue**. 

   ![Selecting the &quot;Azure Blob Storage&quot; tile](<../../_media/select_azure_storage_ad5159.png>)
1. For **Storage account name**, select the name from the list, and then select **Save**. 

   ![Box for specifying the storage account name](<../../_media/new_azure_storage_linked_service_7bed94.png>)

### Create an on-demand HDInsight linked service

1. Select the **+ New** button again to create another linked service. 
1. In the **New Linked Service** window, select **Compute** > **Azure HDInsight**, and then select **Continue**. 

   ![Selecting the &quot;Azure HDInsight&quot; tile](<../../_media/select_azure_hdinsight_56acf9.png>)
1. In the **New Linked Service** window, complete the following steps: 

   a. For **Name**, enter **AzureHDInsightLinkedService**.
   
   b. For **Type**, confirm that **On-demand HDInsight** is selected.
   
   c. For **Azure Storage Linked Service**, select **AzureBlobStorage1**. You created this linked service earlier. If you used a different name, specify the right name here. 
   
   d. For **Cluster type**, select **spark**.
   
   e. For **Service principal id**, enter the ID of the service principal that has permission to create an HDInsight cluster. 
   
      This service principal needs to be a member of the Contributor role of the subscription or the resource group in which the cluster is created. For more information, see [Create a Microsoft Entra application and service principal](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal). The **Service principal id** is equivalent to the *Application ID*, and a **Service principal key** is equivalent to the value for a *Client secret*.
   
   f. For **Service principal key**, enter the key. 
   
   g. For **Resource group**, select the same resource group that you used when you created the data factory. The Spark cluster is created in this resource group. 
   
   h. Expand **OS type**.
   
   i. Enter a name for **Cluster user name**. 
   
   j. Enter the **Cluster password** for the user. 
   
   k. Select **Finish**. 

   ![HDInsight linked service settings](<../../_media/azure_hdinsight_linked_service_settings_09eb02.png>)

> **Note**
> Azure HDInsight limits the total number of cores that you can use in each Azure region that it supports. For the on-demand HDInsight linked service, the HDInsight cluster is created in the same Azure Storage location that's used as its primary storage. Ensure that you have enough core quotas for the cluster to be created successfully. For more information, see [Set up clusters in HDInsight with Hadoop, Spark, Kafka, and more](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/hdinsight-hadoop-provision-linux-clusters).
