---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_ingest_data_into_fabric_from_azure_dat/02_Demo_Set_up_authentication"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to ingest data into Fabric using the Azure Data Factory Copy activity - Demo: Set up authentication

[← Azure Data Factory Lakehouse Connector + Authentication](<01_Azure_Data_Factory_Lakehouse_Conne.md>) · [Demo: Write to a Fabric Lakehouse table with an ADF pipeline →](<03_Demo_Write_to_a_Fabric_Lakehouse_t.md>) · section 2/4 of [How to ingest data into Fabric using the Azure Data Factory Copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to easily ingest data into Fabric using the Azure Data Factory Copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### App registration service principal

Create or use an existing app registration service principal (SPN). Follow the steps in [Register an application with Microsoft Entra ID and create a service principal](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal#register-an-application-with-microsoft-entra-id-and-create-a-service-principal).

> **Note**
> You do not need to assign a Redirect URI.

![Screenshot showing the details of a new service principal.](<../../_media/choose_existing_service_principal_7e8d03.png>)

### Security group

Create a new Microsoft Entra Security Group or use an existing one then add the SPN to it. Follow the steps in [Create a basic group and add members](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups#create-a-basic-group-and-add-members) to create a Microsoft Entra Security Group.

![Screenshot showing where to add members to a security group.](<../../_media/security_group_38e569.png>)

### Power BI admin portal

From the [Power BI admin portal](https://msit.powerbi.com/admin-portal), navigate to Developer settings and select **Allow service principals to use Power BI APIs**, then enable it. Then add the Security Group from the previous step. For more information on the Power BI admin portal tenant settings, see [Tenant settings](https://learn.microsoft.com/en-us/admin/tenant-settings-index.md).

![Screenshot showing the Power BI admin portal with the Allow service principals to user Power BI APIs option expanded and enabled.](<../../_media/power_bi_admin_portal_100414.png>)

> **Note**
> Please ensure the setting **Users can access data stored in OneLake with apps external to Fabric** is enabled. Refer to [Allow apps running outside of Fabric to access data via OneLake](https://learn.microsoft.com/en-us/fabric/onelake/security/fabric-onelake-security#allow-apps-running-outside-of-fabric-to-access-data-via-onelake).

### Workspace

Add the SPN or the service group to the workspace with **Member**, **Contributor**, or **Admin** access.

### Azure Data Factory: Linked service

From [Azure Data Factory](https://adf.azure.com), create a new **Microsoft Fabric Lakehouse** linked service.

> **Note**
> To find the workspace and Lakehouse IDs, navigate to your Fabric Lakehouse and identify it from the URL. For example:
> https://./fabricgroups/**&lt;Workspace ID&gt;>**/lakehouses/**&lt;Lakehouse ID&gt;**

### Azure Data Factory: Dataset

Create a Dataset that references the Microsoft Fabric Lakehouse linked service. 

> **Note**
> Select **None** for the **Import schema** option if the table does not exist yet and you are manually specifying a new table name.

![Screenshot showing the New dataset dialog with the Microsoft Fabric Lakehouse Table dataset type selected.](<../../_media/lakehouse_dataset_c94969.png>)

![Screenshot showing the dataset Set properties dialog with the Import schema option set to None.](<../../_media/dataset_properties_5b6a3c.png>)
