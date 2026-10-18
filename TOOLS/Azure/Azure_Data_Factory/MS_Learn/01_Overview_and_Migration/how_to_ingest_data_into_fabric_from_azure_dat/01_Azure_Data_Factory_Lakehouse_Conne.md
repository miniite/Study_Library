---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_ingest_data_into_fabric_from_azure_dat/01_Azure_Data_Factory_Lakehouse_Conne"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to ingest data into Fabric using the Azure Data Factory Copy activity - Azure Data Factory Lakehouse Connector + Authentication

[← overview](<_index.md>) · [Demo: Set up authentication →](<02_Demo_Set_up_authentication.md>) · section 1/4 of [How to ingest data into Fabric using the Azure Data Factory Copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to easily ingest data into Fabric using the Azure Data Factory Copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Azure Data Factory Lakehouse Connector

A new Lakehouse linked service connector and two new Datasets are now available for customers who want to start reading from and writing to the Microsoft Fabric Lakehouse. For a complete guide on the Lakehouse Connector, refer to [Copy and transform data in Microsoft Fabric Lakehouse Files (Preview)](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-lakehouse).

### Azure Data Factory linked service

The Microsoft Fabric Lakehouse connector requires a service principal (SPN)/app registration for authentication. To get started, you must create a new SPN or use an existing one. Microsoft Fabric allows for SPN access to either specific security groups or for the entire organization. If a specific security group is the option your organization uses, then the SPN used in the Lakehouse connector must belong to a security group that is added to the allowlist.

> **Note**
> Power BI API permissions (Delegated) are not needed

### Access to Power BI APIs

From the Power BI admin portal, the Power BI tenant admin must enable **Allow service principals to use Power BI APIs**. The security group must be specified under the **Allow service principals to use Power BI APIs** setting or you can enable for the entire organization.

For a complete guide, refer to [Embed Power BI content in an embedded analytics application with service principal and an application secret](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embed-service-principal#step-2---create-an-azure-ad-security-group).

> **Note**
> When assigning the Security Group to the Workspace, there might be a delay for the service principal to be granted access to the Workspace due to permissions caching in Azure. If you require immediate access, you can use PowerShell to force a refresh of the user’s permissions. To do so, Open PowerShell as Administrator, then run the following commands:
>
> ``Install-Module -Name MicrosoftPowerBIMgmt``\
> ``Connect-PowerBIServiceAccount -Tenant '<TENANT ID>' -ServicePrincipal -Credential (Get-Credential)``\
> ``Get-PowerBIWorkspace``\
> ``Invoke-PowerBIRestMethod -URL 'https://api.powerbi.com/v1.0/myorg/RefreshUserPermissions' -Method Post -Body ''``\
> ``Get-PowerBIWorkspace``

### Workspace access

Once the Security Group is added, the Security Group or the service principal must also be added to each Workspace as [Member, Contributor, or Admin](https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces#-workspace-roles). Refer to [Give users access to workspaces](https://learn.microsoft.com/en-us/fabric/fundamentals/give-access-workspaces) for more details.
