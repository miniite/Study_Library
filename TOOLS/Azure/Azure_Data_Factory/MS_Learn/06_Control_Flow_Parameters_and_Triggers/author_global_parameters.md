---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/author_global_parameters"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/author-global-parameters"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Global parameters in Azure Data Factory

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/author-global-parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Set global parameters for each of your Azure Data Factory environments
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/author-global-parameters](https://learn.microsoft.com/en-us/azure/data-factory/author-global-parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Global parameters are constants across a data factory that pipelines can consume in any expression. They're useful when you have multiple pipelines with identical parameter names and values. When promoting a data factory using the continuous integration and deployment process (CI/CD), you can override these parameters in each environment. 

## Creating global parameters

To create a global parameter, go to the *Global parameters* tab in the **Manage** section. Select **New** to open the creation side-nav.

![Screenshot that highlights the New button you select to create global parameters.](<../_media/create_global_parameter_1_431b61.png>)

In the side-nav, enter a name, select a data type, and specify the value of your parameter.

![Screenshot that shows where you add the name, data type, and value for the new global parameter.](<../_media/create_global_parameter_2_c170ce.png>)

After a global parameter is created, you can edit it by clicking the parameter's name. To alter multiple parameters at once, select **Edit all**.

![Create global parameters](<../_media/create_global_parameter_3_3d173a.png>)

## Using global parameters in a pipeline

Global parameters can be used in any [pipeline expression](<control_flow_expression_language_functions/_index.md>). If a pipeline is referencing another resource such as a dataset or data flow, you can pass down the global parameter value via that resource's parameters. Global parameters are referenced as `pipeline().globalParameters.<parameterName>`.

![Using global parameters](<../_media/expression_global_parameters_b186a9.png>)

## <a name="cicd"></a> Global parameters in CI/CD

We recommend including global parameters in the ARM template during the CI/CD. The new mechanism of including global parameters in the ARM template (from 'Manage hub' -> 'ARM template' -> ‘Include global parameters in ARM template') as illustrated in the following image, won't conflict/ override the factory-level settings as it used to do earlier, hence not requiring extra PowerShell for global parameters deployment during CI/CD.

![Screenshot of 'Include in ARM template'.](<../_media/include_arm_template_752c1b.png>)

> **Note**
> We moved the UI experience for including global parameters from the 'Global parameters' section to the 'ARM template' section in the Manage hub.

If you're already using the older mechanism (from 'Manage hub' -> 'Global parameters' -> 'Include in ARM template'), you can continue. We'll continue to support it.

The **Parameters** folder in the downloaded ARM template contains JSON files that define the parameters used in the ARM template. Each file corresponds to a specific global parameter.

If you're using the older flow of integrating global parameters in your continuous integration and deployment solution, it continues to work:

* Include global parameters in the ARM template (from 'Manage hub' -> 'Global parameters' -> 'Include in ARM template')
![Screenshot of deprecated 'Include in ARM template'.](<../_media/include_arm_template_deprecated_c19eae.png>)

* Deploy global parameters via a PowerShell script

We strongly recommend using the new mechanism of including global parameters in the ARM template (from 'Manage hub' -> 'ARM template' -> 'Include global parameters in an ARM template') since it makes the CICD with global parameters much more straightforward and easier to manage.

> **Note**
> The **Include global parameters in an ARM template** configuration is only available in "Git mode". Currently it's disabled in "live mode" or "Data Factory" mode.  

> **Warning**
>You can't use  ‘-‘ in the parameter name. You receive an errorcode "{"code":"BadRequest","message":"ErrorCode=InvalidTemplate,ErrorMessage=The expression >'pipeline().globalParameters.myparam-dbtest-url' isn't valid: .....}". But, you can use the ‘_’ in the parameter name. 

## Related content

* Learn about Azure Data Factory's [continuous integration and deployment process](<../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_improvements/_index.md>)
* Learn how to use the [control flow expression language](<control_flow_expression_language_functions/_index.md>)
