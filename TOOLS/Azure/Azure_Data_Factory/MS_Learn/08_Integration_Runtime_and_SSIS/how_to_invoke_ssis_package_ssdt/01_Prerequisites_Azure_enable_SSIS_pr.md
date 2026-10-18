---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssdt/01_Prerequisites_Azure_enable_SSIS_pr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execute SSIS packages in Azure from SSDT - Prerequisites + Azure-enable SSIS projects

[← overview](<_index.md>) · [Connect Azure-enabled projects to SSIS in Azure Data Factory →](<02_Connect_Azure_enabled_projects_to.md>) · section 1/5 of [Execute SSIS packages in Azure from SSDT](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to execute SSIS packages in Azure from SSDT.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To use this feature, please download and install the latest SSDT with SSIS Projects extension for Visual Studio (VS) from [here](https://marketplace.visualstudio.com/items?itemName=SSIS.SqlServerIntegrationServicesProjects). Alternatively, you can also download and install the latest SSDT as a standalone installer from [here](https://learn.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt#ssdt-for-vs-2017-standalone-installer).

### Creating new Azure-enabled SSIS projects

On SSDT, you can create new Azure-enabled SSIS projects using the **Integration Services Project (Azure-Enabled)** template.

   ![New Azure-enabled SSIS project](<../../_media/ssdt_azure_enabled_new_project_ea28c9.png>)

After the Azure-enabled project is created, you will be prompted to connect to SSIS in Azure Data Factory.

   ![Connect Azure-SSIS IR prompt](<../../_media/ssdt_azure_enabled_integration_runtime_c_92328b.png>)

If you want to connect to your Azure-SSIS IR right away, see [Connecting to Azure-SSIS IR](#connectssisir) for more details. You can also connect later by right-clicking on your project node in the Solution Explorer window of SSDT to pop up a menu. Next, select the **Connect to SSIS in Azure Data Factory** item in **SSIS in Azure Data Factory** submenu.

### <a name="azureenableproject"></a> Azure-enabling existing SSIS projects

For existing SSIS projects, you can Azure-enable them by following these steps:

1. Right-click on your project node in the Solution Explorer window of SSDT to pop up a menu. Next, select the **Azure-Enabled Project** item in **SSIS in Azure Data Factory** submenu to launch the **Azure-Enabled Project Wizard**.

   ![Azure-enable existing SSIS project](<../../_media/ssdt_azure_enabled_for_existing_project_c4245d.png>)

2. On the **Select Visual Studio Configuration** page, select your existing VS configuration to apply package execution settings in Azure. You can also create a new one if you haven't done so already, see [Creating a new VS configuration](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-create-and-edit-configurations). We recommend that you have at least two different VS configurations for package executions in the local and cloud environments, so you can Azure-enable your project against the cloud configuration. In this way, if you've parameterized your project or packages, you can assign different values to your project or package parameters at run-time based on the different execution environments (either on your local machine or in Azure). For example, see [Switching package execution environments](#switchenvironment).

   ![Select Visual Studio configuration](<../../_media/ssdt_azure_enabled_select_visual_studio_760184.png>)

3. Azure-enabling your existing SSIS projects requires you to set their target server version to be the latest one supported by Azure-SSIS IR. Azure-SSIS IR is currently based on **SQL Server 2017**. Please ensure that your packages don't contain additional components that are unsupported on SQL Server 2017. Please also ensure that all compatible additional components have also been installed on your Azure-SSIS IR via custom setups, see [Customizing your Azure-SSIS IR](<../how_to_configure_azure_ssis_ir_custom_setup/_index.md>). Select the **Next** button to continue.

   ![Switch target server version](<../../_media/ssdt_azure_enabled_switch_target_server_182ed4.png>)

4. See [Connecting to Azure-SSIS IR](#connectssisir) to complete connecting your project to Azure-SSIS IR.
