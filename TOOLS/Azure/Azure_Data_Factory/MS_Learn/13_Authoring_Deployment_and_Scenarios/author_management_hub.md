---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/author_management_hub"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/author-management-hub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Management hub in Azure Data Factory

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/author-management-hub)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage your connections, source control configuration and global authoring properties in the Azure Data Factory management hub
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/author-management-hub](https://learn.microsoft.com/en-us/azure/data-factory/author-management-hub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The management hub, accessed by the *Manage* tab in the Azure Data Factory UX, is a portal that hosts global management actions for your data factory. Here, you can manage your connections to data stores and external computes, source control configuration, and trigger settings.

## Manage connections

### Linked services

Linked services define the connection information for Azure Data Factory to connect to external data stores and compute environments. For more information, see [linked services concepts](<../04_Core_Concepts/concepts_linked_services/_index.md>). Linked service creation, editing, and deletion is done in the management hub.

![Manage linked services](<../_media/management_hub_linked_services_7ee8ff.png>)

### Integration runtimes

An integration runtime is a compute infrastructure used by Azure Data Factory to provide data integration capabilities across different network environments. For more information, learn about [integration runtime concepts](<../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>). In the management hub, you can create, delete, and monitor your integration runtimes.

![Manage integration runtimes](<../_media/management_hub_integration_runtime_a3306c.png>)

## Manage source control

### Git configuration

You can view/ edit all the Git-related information under the Git configuration settings in the management hub. 

Last published commit information is listed as well and can help to understand the precise commit, which was last published/ deployed across environments. It can also be helpful when doing Hot Fixes in production.

For more information, learn about [source control in Azure Data Factory](<source_control/_index.md>).

![Manage git repo](<../_media/management_hub_git_f245de.png>)

### Parameterization template

To override the generated Resource Manager template parameters when publishing from the collaboration branch, you can generate or edit a custom parameters file. For more information, learn how to [use custom parameters in the Resource Manager template](<continuous_integration_delivery_resource_mana/_index.md>). The parameterization template is only available when working in a git repository. If the *arm-template-parameters-definition.json* file doesn't exist in the working branch, editing the default template will generate it.

![Manage custom params](<../_media/management_hub_custom_parameters_361fd2.png>)

## Manage authoring

### Triggers

Triggers determine when a pipeline run should be kicked off. Currently triggers can be on a wall clock schedule, operate on a periodic interval, or depend on an event. For more information, learn about [trigger execution](<../04_Core_Concepts/concepts_pipeline_execution_triggers/04_Trigger_Types.md#trigger-types>). In the management hub, you can create, edit, delete, or view the current state of a trigger.

![Screenshot that shows where to create, edit, delete, nor view the current state of a trigger.](<../_media/management_hub_triggers_0d1367.png>)

### Global parameters

Global parameters are constants across a data factory that can be consumed by a pipeline in any expression. For more information, learn about [global parameters](<../06_Control_Flow_Parameters_and_Triggers/author_global_parameters.md>).

![Create global parameters](<../_media/create_global_parameter_3_3d173a.png>)

## Related content

Learn how to [configure a git repository](<source_control/_index.md>) to your ADF
