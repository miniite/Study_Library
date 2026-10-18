---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/self_hosted_integration_runtime_proxy_ssis/04_Enable_SSIS_packages_to_use_a_prox"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a self-hosted IR as a proxy for an Azure-SSIS IR - Enable SSIS packages to use a proxy

[← Configure an Azure-SSIS IR with your self-hosted IR as a proxy](<03_Configure_an_Azure_SSIS_IR_with_yo.md>) · [Debug the on-premises tasks and cloud staging tasks →](<05_Debug_the_on_premises_tasks_and_cl.md>) · section 4/7 of [Configure a self-hosted IR as a proxy for an Azure-SSIS IR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to configure a self-hosted integration runtime as a proxy for an Azure-SSIS Integration Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By using the latest SSDT as either the SSIS Projects extension for Visual Studio or a standalone installer, you can find a new `ConnectByProxy` property in the connection managers for supported data flow components and `ExecuteOnProxy` property in Execute SQL/Process Tasks.
* [Download the SSIS Projects extension for Visual Studio](https://marketplace.visualstudio.com/items?itemName=SSIS.SqlServerIntegrationServicesProjects)
* [Download the standalone installer](https://learn.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt#ssdt-for-vs-2017-standalone-installer)   

When you design new packages containing Data Flow Tasks with components that access data on premises, you can enable the `ConnectByProxy` property by setting it to *True* in the **Properties** pane of relevant connection managers.

When you design new packages containing Execute SQL/Process Tasks that run on premises, you can enable the `ExecuteOnProxy` property by setting it to *True* in the **Properties** pane of relevant tasks themselves.

![Enable ConnectByProxy/ExecuteOnProxy property](<../../_media/shir_proxy_properties_ff9a44.png>)

You can also enable the `ConnectByProxy`/`ExecuteOnProxy` properties when you run existing packages, without having to manually change them one by one. There are two options:
- **Option A**: Open, rebuild, and redeploy the project containing those packages with the latest SSDT to run on your Azure-SSIS IR. You can then enable the `ConnectByProxy` property by setting it to *True* for the relevant connection managers that appear on the **Connection Managers** tab of **Execute Package** pop-up window when you're running packages from SSMS.

  ![Enable ConnectByProxy/ExecuteOnProxy property2](<../../_media/shir_connection_managers_tab_ssms_d32f0d.png>)

  You can also enable the `ConnectByProxy` property by setting it to *True* for the relevant connection managers that appear on the **Connection Managers** tab of [Execute SSIS Package activity](<../how_to_invoke_ssis_package_ssis_activity/_index.md>) when you're running packages in Data Factory pipelines.
  
  ![Enable ConnectByProxy/ExecuteOnProxy property3](<../../_media/shir_connection_managers_tab_ssis_activi_a30c31.png>)

- **Option B:** Redeploy the project containing those packages to run on your SSIS IR. You can then enable the `ConnectByProxy`/`ExecuteOnProxy` properties by providing their property paths, `\Package.Connections[YourConnectionManagerName].Properties[ConnectByProxy]`/`\Package\YourExecuteSQLTaskName.Properties[ExecuteOnProxy]`/`\Package\YourExecuteProcessTaskName.Properties[ExecuteOnProxy]`, and setting them to *True* as property overrides on the **Advanced** tab of **Execute Package** pop-up window when you're running packages from SSMS.

  ![Enable ConnectByProxy/ExecuteOnProxy property4](<../../_media/shir_advanced_tab_ssms_7ec448.png>)

  You can also enable the `ConnectByProxy`/`ExecuteOnProxy` properties by providing their property paths, `\Package.Connections[YourConnectionManagerName].Properties[ConnectByProxy]`/`\Package\YourExecuteSQLTaskName.Properties[ExecuteOnProxy]`/`\Package\YourExecuteProcessTaskName.Properties[ExecuteOnProxy]`, and setting them to *True* as property overrides on the **Property Overrides** tab of [Execute SSIS Package activity](<../how_to_invoke_ssis_package_ssis_activity/_index.md>) when you're running packages in Data Factory pipelines.
  
  ![Enable ConnectByProxy/ExecuteOnProxy property5](<../../_media/shir_property_overrides_tab_ssis_activit_458eda.png>)
