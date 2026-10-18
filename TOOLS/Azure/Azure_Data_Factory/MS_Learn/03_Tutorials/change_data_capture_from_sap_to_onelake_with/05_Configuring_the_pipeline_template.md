---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with/05_Configuring_the_pipeline_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory - Configuring the pipeline template

[← Create the Lakehouse linked service in ADF or Synapse](<04_Create_the_Lakehouse_linked_servic.md>) · [overview ↑](<_index.md>) · section 5/5 of [Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the setup of the linked services completed, you can import the template and adjust it for your source object.

1. From the pipeline menu, choose **+** to add a new resource, then select **Pipeline** and **Template gallery**.

   ![Screenshot showing where to choose a template in the ADF studio's Template gallery.](<../../_media/select_pipeline_template_7bb40a.png>)

1. The **Template gallery** dialog appears. Find the **Copy change data from SAP to Fabric Lakehouse table** template, select it, and select **Continue**.

   ![Screenshot showing the template selected in the Template gallery.](<../../_media/select_sap_to_fabric_template_aa55d6.png>)

1. The configuration screen opens, in which you specify the linked services to be used to instantiate the template. Enter the linked services created in the prior sections. The first linked service is the one required for the staging folder in ADLS Gen2, the second one is connection to the SAP source and the third one connects to Microsoft Fabric Lakehouse:

   ![Screenshot showing how to configure the pipeline template.](<../../_media/configure_pipeline_template_8b8abe.png>)

1. After you configure the template, ADF creates the new pipeline, and you can make any adjustments you require for your specific setup. As a first step, configure the staging folder to intermediately store the change data from SAP before it's merged with your delta table in Fabric. Select on the data flow activity in the pipeline and select the **Settings** tab. In the **Staging** properties you can see the staging linked service configured in the last step. Enter a **Staging storage folder**.

1. Double select on the data flow activity in the pipeline open the mapping dataflow to configure your source and sink. First, select the SAP CDC source transfer, and select the **Source options** tab. Provide the detail properties of your source object in **ODP context**, **ODP name** and **Key columns** (as a JSON array). Then select a **Run mode**. For details on these properties, refer to [Azure Data Factory documentation for SAP change data capture capabilities](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture).

1. Select the sink transformation of the data flow, and then select the **Settings** tab, and enter the **Table name** for the Lakehouse table in your Fabric workspace. Select the radio button **Custom expression** of the **Key columns** property and enter the key columns of your source as a JSON array.

1. Publish your changes.

## Retrieve the data

1. Navigate back to the pipeline and trigger a pipeline run:

1. Switch to the monitoring experience and wait for your pipeline run to complete:

1. Open your Lakehouse in your Fabric workspace. Under **Tables**, you see the newly created Lakehouse table. In the right of your screen, a preview of the data you loaded from SAP is displayed.

   ![Screenshot showing the imported data from SAP in the Lakehouse table.](<../../_media/view_data_in_lakehouse_bf82ff.png>)

## Related content

- [Overview and architecture of SAP CDC capabilities in ADF and Synapse](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture)
- [Transform data from an SAP ODP source using the SAP CDC connector](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-change-data-capture)
