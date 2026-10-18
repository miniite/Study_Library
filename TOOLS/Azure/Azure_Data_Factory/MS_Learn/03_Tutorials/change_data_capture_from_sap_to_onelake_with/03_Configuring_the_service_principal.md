---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with/03_Configuring_the_service_principal"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory - Configuring the service principal

[← Setting up connectivity to the SAP source system](<02_Setting_up_connectivity_to_the_SAP.md>) · [Create the Lakehouse linked service in ADF or Synapse →](<04_Create_the_Lakehouse_linked_servic.md>) · section 3/5 of [Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuring the service principle requires two steps. First, create the service principal in Microsoft Entra ID. Then, add the service principal as a member to the Fabric workspace.

Let’s start with Microsoft Entra ID.

1. Navigate to Azure portal and select **Microsoft Entra ID** from the left-hand side menu. Copy the **Tenant ID** for later use.

   ![Screenshot showing where to find the Microsoft Entra ID in the Azure portal.](<../../_media/capture_microsoft_entra_id_081a22.png>)

1. To create the service principal, select **App registrations** and **+ New registration**.

   ![Screenshot showing where to create a new service principal app registration.](<../../_media/create_new_service_principal_df7805.png>)

1. Enter a **Name** for the application. The name is the same as the service principal name, so copy it for later use.
1. Select **Accounts in this organizational directory only**.
1. Then select **Register**.

   ![Screenshot showing where to provide the new app registration name and account type.](<../../_media/register_application_9ac812.png>)

1. Copy the **Application (client) ID**. This step is required in the linked service definition in ADF later. Then select **Add a certificate or secret**.

   ![Screenshot showing where to find the Application (client) ID and add a certificate or secret.](<../../_media/add_certificate_or_secret_c02467.png>)

1. Select **+ New client secret**. Add a **Description** and **expiration policy**.

   ![Screenshot showing where to add a new client secret, description, and expiration policy.](<../../_media/add_new_client_secret_466402.png>)

1. Copy the **Value** of the client secret. This step completes the service principal configuration in Microsoft Entra ID.

   ![Screenshot showing where to find the client secret value.](<../../_media/client_secret_value_6c3b5c.png>)

Next, we add the service principal as a **contributor** or **admin** to your Microsoft Fabric workspace.

1. Navigate to your workspace and select **Manage access**.

1. Enter the **name** of the service principal, select the **Contributor** or **Admin** role and select **Add**. The service principal can now be used to connect ADF to your workspace.
