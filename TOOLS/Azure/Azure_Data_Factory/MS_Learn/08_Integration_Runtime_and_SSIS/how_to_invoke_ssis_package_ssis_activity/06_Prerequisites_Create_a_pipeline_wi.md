---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity/06_Prerequisites_Create_a_pipeline_wi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run an SSIS package with the Execute SSIS Package activity in Azure portal - Prerequisites + Create a pipeline with an Execute SSIS Package activity - Property Overrides tab

[← Prerequisites + Create a pipeline with an Execute SSIS Package activity - Connection Managers tab](<05_Prerequisites_Create_a_pipeline_wi.md>) · [Run the pipeline →](<07_Run_the_pipeline.md>) · section 6/8 of [Run an SSIS package with the Execute SSIS Package activity in Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Execute SSIS Package activity and the Azure Data Factory Studio portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **Property Overrides** tab of Execute SSIS Package activity, complete the following steps.

![Set properties on the Property Overrides tab](<../../_media/ssis_activity_property_overrides_3dc64b.png>)

   1. Enter the paths of existing properties in your selected package one by one to assign values to them manually. Make sure that they exist and are correctly entered for your package execution to succeed. For example, to override the value of your user variable, enter its path in the following format: `\Package.Variables[User::<variable name>].Value`. 

      You can obtain the correct **PROPERTY PATH** for any package property by opening the package that contains it on SSDT. After the package is opened, select its control flow and **Configurations** property on the **Properties** window of SSDT. Next, select the ellipsis (**...**) button next to its **Configurations** property to open the **Package Configurations Organizer** that's normally used to [create package configurations in Package Deployment Model](https://learn.microsoft.com/en-us/sql/integration-services/packages/legacy-package-deployment-ssis#create-package-configurations). 

      ![Get package properties from SSDT - Configurations property](<../../_media/ssdt_package_properties_67ed2e.png>)

      On the **Package Configurations Organizer**, select the **Enable package configurations** check box and the **Add...** button to open the **Package Configuration Wizard**. 
      
      On the **Package Configuration Wizard**, select the **XML configuration file** item in **Configuration type** dropdown menu and the **Specify configuration settings directly** button, enter your configuration file name, and select the **Next >** button. 

      ![Get package properties from SSDT - Configurations organizer](<../../_media/ssdt_package_properties2_aa016f.png>)

      Finally, select the package properties whose path you want and the **Next >** button.  You can now see, copy & paste the package property paths you want and save them in your configuration file. With this info, you can override the values of any package properties at run-time. 

      ![Get package properties from SSDT - Configuration wizard](<../../_media/ssdt_package_properties3_6bf440.png>)
   
   1. If you used the **EncryptSensitiveWithUserKey** protection level when you created your package via SSDT and **File System (Package)**, **File System (Project)**, **Embedded package**, or **Package store** is selected as your package location, you also need to reenter your sensitive package properties to assign values to them on this tab. 
   
When you assign values to your package properties, you can add dynamic content by using expressions, functions, Data Factory system variables, and Data Factory pipeline parameters or variables.

The values assigned in configuration files and on the **SSIS Parameters** tab can be overridden by using the **Connection Managers** or **Property Overrides** tabs. The values assigned on the **Connection Managers** tab can also be overridden by using the **Property Overrides** tab.

To validate the pipeline configuration, select **Validate** on the toolbar. To close the **Pipeline Validation Report**, select **>>**.

To publish the pipeline to Data Factory, select **Publish All**.
