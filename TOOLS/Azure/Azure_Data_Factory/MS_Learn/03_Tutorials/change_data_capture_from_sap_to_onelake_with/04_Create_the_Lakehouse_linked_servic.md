---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with/04_Create_the_Lakehouse_linked_servic"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory - Create the Lakehouse linked service in ADF or Synapse

[← Configuring the service principal](<03_Configuring_the_service_principal.md>) · [Configuring the pipeline template →](<05_Configuring_the_pipeline_template.md>) · section 4/5 of [Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now we’re ready to configure the Lakehouse linked service in ADF or Synapse.

1. Open your ADF or Synapse workspace, select the **Manage** tool and select **Linked services**. Then select **+ New**.

   ![Screenshot showing where to add a new linked service in ADF or Synapse.](<../../_media/add_new_linked_service_5a4759.png>)

1. Search for “Lakehouse”, select the **Microsoft Fabric Lakehouse** linked service type, and select **Continue**.

   ![Screenshot showing how to find the Microsoft Fabric Lakehouse linked service.](<../../_media/new_fabric_lakehouse_linked_service_2e119e.png>)

1. Assign a **Name** to the linked service, select **Enter manually** and configure the **Fabric workspace ID** and **Lakehouse object ID** values copied from the Fabric URL earlier.

   - In the **Tenant** property, provide the Tenant ID you copied in step 1 of the service principal configuration in Microsoft Entra ID.
   - For **Service principal ID**, provide the Application (client) ID (not the service principal name!) copied in step 6 of the service principal configuration.
   - For **Service principal key**, provide the client secret value copied in step 8 of the service principal configuration.

   Verify that the connection can be established successfully and select **Create**.

   ![Screenshot showing the configuration of the Fabric Lakehouse linked service in ADF.](<../../_media/lakehouse_linked_service_configuration_53a9d2.png>)
