---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_odata/07_Copy_data_from_Project_Online"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-odata"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from an OData source by using Azure Data Factory or Synapse Analytics - Copy data from Project Online

[← Data type mapping for OData](<06_Data_type_mapping_for_OData.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data from an OData source by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data from OData sources to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-odata](https://learn.microsoft.com/en-us/azure/data-factory/connector-odata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Project Online requires user-based OAuth, which is not supported by Azure Data Factory. To copy data from Project Online, you can use the OData connector and an access token obtained from tools like Postman.

> **Caution**
> The access token expires in 1 hour by default, you need to get a new access token when it expires.

1. Use **Postman** to get the access token:

    > **Note**
    > Postman is a used by some developers for testing remote web APIs. However, there are some security and privacy risks associated with its usage. This article does not endorse the use of Postman for production environments. Please use it at your own risk.

    1. Navigate to **Authorization** tab on the Postman Website.
    1. In the **Type** box, select **OAuth 2.0**, and in the **Add authorization data to** box, select **Request Headers**.
    1. Fill the following information in the **Configure New Token** page to get a new access token: 
       - **Grant type**: Select **Authorization Code**.
       - **Callback URL**: Enter `https://www.localhost.com/`.
       - **Auth URL**: Enter `https://login.microsoftonline.com/common/oauth2/authorize?resource=https://<your tenant name>.sharepoint.com`. Replace `<your tenant name>` with your own tenant name. 
       - **Access Token URL**: Enter `https://login.microsoftonline.com/common/oauth2/token`.
       - **Client ID**: Enter your Microsoft Entra service principal ID.
       - **Client Secret**: Enter your service principal secret.
       - **Client Authentication**: Select **Send as Basic Auth header**.
    1. You will be asked to sign in with your username and password.
    1. Once you get your access token, please copy and save it for the next step.

    ![Screenshot of using Postman to get the access token.](<../../_media/odata_project_online_postman_access_toke_fb8493.png>)

1. Create the OData linked service:
    - **Service URL**: Enter `https://<your tenant name>.sharepoint.com/sites/pwa/_api/Projectdata`. Replace `<your tenant name>` with your own tenant name. 
    - **Authentication type**: Select **Anonymous**.
    - **Auth headers**:
        - **Property name**: Choose **Authorization**.
        - **Value**: Enter `Bearer <access token from step 1>`.
    - Test the linked service.

    ![Create OData linked service](<../../_media/odata_project_online_linked_service_1eb0f1.png>)

1. Create the OData dataset:
    1. Create the dataset with the OData linked service created in step 2.
    1. Preview data.
 
    ![Preview data](<../../_media/odata_project_online_preview_data_bee1bf.png>)

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

For a list of data stores that Copy Activity supports as sources and sinks, see [Supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
