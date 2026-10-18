---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_prepare_linked_servic"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prepare-linked-service-source-dataset"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a linked service and source dataset for the SAP CDC connector

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prepare-linked-service-source-dataset)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up a linked service and source dataset to use with the SAP CDC (change data capture) connector in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prepare-linked-service-source-dataset](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prepare-linked-service-source-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Learn how to set up the linked service and source dataset for the SAP CDC connector in Azure Data Factory.

## Set up a linked service

To set up an SAP CDC linked service:

1. In Azure Data Factory Studio, go to the Manage hub of your data factory. In the menu under **Connections**, select **Linked services**. Select **New** to create a new linked service.

    ![Screenshot of the Manage hub in Azure Data Factory Studio, with the New linked service button highlighted.](<../_media/sap_cdc_new_linked_service_ccddc8.png>)

1. In **New linked service**, search for **SAP**. Select **SAP CDC**, and then select **Continue**.

   ![Screenshot of the linked service source selection, with SAP CDC selected.](<../_media/sap_cdc_linked_service_selection_216d7e.png>)

1. Set the linked service properties. Many of the properties are similar to SAP Table linked service properties. For more information, see [Linked service properties](<../05_Connectors_and_Data_Movement/connector_sap_table/04_Linked_service_properties.md#linked-service-properties>).

   1. In **Name**, enter a unique name for the linked service.
   1. In **Connect via integration runtime**, select your self-hosted integration runtime.
   1. In **Server name**, enter the mapped server name for your SAP system.
   1. In **Subscriber name**, enter a unique name to register and identify this Data Factory connection as a subscriber that consumes data packages that are produced in the Operational Delta Queue (ODQ) by your SAP system. For example, you might name it `<YOUR_DATA_FACTORY_NAME>_<YOUR_LINKED_SERVICE_NAME>`. Make sure to only use upper case letters. Also be sure that the total character count doesn't exceed 32 characters, or SAP will truncate the name. This can be an issue if your factory and linked services both have long names.

    Make sure you assign a unique subscriber name to every linked service connecting to the same SAP system. This will make monitoring and trouble shooting on SAP side much easier.

    ![Screenshot of the SAP CDC linked service configuration.](<../_media/sap_cdc_linked_service_configuration_dfc793.png>)

1. Select **Test connection**, and then select **Create**.

## Set up the source dataset

1. In Azure Data Factory Studio, go to the Author hub of your data factory. In **Factory Resources**, under **Datasets** > **Dataset Actions**, select **New dataset**.

   ![Screenshot that shows creating a new pipeline in the Data Factory Studio Author hub.](<../_media/sap_cdc_new_dataset_d51e28.png>)  

1. In **New dataset**, search for **SAP**. Select **SAP CDC**, and then select **Continue**.

    ![Screenshot of the SAP CDC dataset type in the New dataset dialog.](<../_media/sap_cdc_source_dataset_selection_7c9c32.png>)

1. In **Set properties**, enter a name for the SAP CDC linked service data source. In **Linked service**, select the dropdown and select **New**.

1. Select your SAP CDC linked service for the new source dataset and set the rest of the properties for the linked service:

   1. In **Connect via integration runtime**, select your self-hosted integration runtime.

   1. In **ODP context**, select the context of the ODP data extraction. Here are some examples:

       - To extract ABAP CDS views from S/4HANA, select **ABAP_CDS**.
       - To extract InfoProviders or InfoObjects from SAP BW or BW/4HANA, select **BW**.
       - To extract SAP extractors from SAP ECC, select **SAPI**.
       - To extract SAP application tables from SAP source systems via SAP LT replication server as a proxy, select **SLT~\<your queue alias\>**.

       If you want to extract SAP application tables, but you don’t want to use SAP Landscape Transformation Replication Server (SLT) as a proxy, you can create SAP extractors by using the RSO2 transaction code or Core Data Services (CDS) views with the tables. Then, extract the tables directly from your SAP source systems by using either an **SAPI** or an **ABAP_CDS** context.

   1. For **ODP name**, under the selected data extraction context, select the name of the data source object to extract. If you connect to your SAP source system by using SLT as a proxy, the **Preview data** feature currently isn't supported.

      To enter the selections directly, select the **Edit** checkbox.
  
    ![Screenshot of the SAP CDC dataset configuration page.](<../_media/sap_cdc_source_dataset_configuration_d3a809.png>)

1. Select **OK** to create your new SAP CDC source dataset.

## Set up a mapping data flow using the SAP CDC dataset as a source

To set up a mapping data flow using the SAP CDC dataset as a source, follow [Transform data with the SAP CDC connector](<../05_Connectors_and_Data_Movement/connector_sap_change_data_capture/02_Transform_data_with_the_SAP_CDC_co.md#transform-data-with-the-sap-cdc-connector>)

## Related content

[Debug the SAP CDC connector by sending self-hosted integration runtime logs](<sap_change_data_capture_debug_shir_logs.md>)
