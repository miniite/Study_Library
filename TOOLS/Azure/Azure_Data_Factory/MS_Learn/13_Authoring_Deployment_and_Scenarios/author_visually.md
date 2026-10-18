---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/author_visually"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/author-visually"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Visual authoring in Azure Data Factory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/author-visually)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use visual authoring in Azure Data Factory and Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/author-visually](https://learn.microsoft.com/en-us/azure/data-factory/author-visually); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The Azure Data Factory and Synapse Analytics user interface (UI) experience lets you visually author and deploy resources for your data factory or Synapse pipelines without having to write any code. You can drag activities to a pipeline canvas, perform test runs, debug iteratively, and deploy and monitor your pipeline runs.

Currently, the UI is only supported in Microsoft Edge and Google Chrome.

## Authoring canvas

**Azure Data Factory**
To open the **authoring canvas**, click on the pencil icon. 

![Authoring Canvas](<../_media/authoring_canvas_69c370.png>)

Here, you author the pipelines, activities, datasets, and data flows that comprise your factory. Similarly, linked services, triggers and integration runtimes can be edited on the [Manage tab](#management-hub). To get started building a pipeline using the authoring canvas, see [Copy data using the copy Activity](<../03_Tutorials/tutorial_copy_data_portal/_index.md>). 

**Synapse Analytics**
To open the **authoring canvas**, click on the pipeline/integrate icon. 

![Authoring Canvas](<../_media/authoring_canvas_synapse_baa7aa.png>)

Here, you author the pipelines and activities in Synapse. Similarly, data flows used by your pipelines can be edited on the Develop tab, and linked services, triggers and integration runtimes associated with them can be edited on the [Manage tab](#management-hub).  To get started building a pipeline using the authoring canvas, see [Copy data using the copy Activity](<../03_Tutorials/tutorial_copy_data_portal/_index.md>). 

---

The default visual authoring experience is directly working with the service. Azure Repos Git or GitHub integration is also supported to allow source control and collaboration for work on your pipelines. To learn more about the differences between these authoring experiences, see [Source control](<source_control/_index.md>).

### Properties pane

For top-level resources such as pipelines, datasets, and data flows, high-level properties are editable in the properties pane on the right-hand side of the canvas. The properties pane contains properties such as name, description, annotations, and other high-level properties. Subresources such as pipeline activities and data flow transformations are edited using the panel at the bottom of the canvas. 

![Properties pane](<../_media/properties_pane_7b1d6b.png>)

The properties pane only opens by default on resource creation. To edit it, click on the properties pane icon located in the top-right corner of the canvas.

### Related resources

In the properties pane, you can see what resources are dependent on the selected resource by selecting the **Related** tab. Any resource that references the current resource will be listed here.

![Related resources](<../_media/related_resources_838c1a.png>)

For example, in the above image, one pipeline and two data flows use the dataset currently selected.

## Management hub

The management hub, accessed by the *Manage* tab in the UI, is a portal that hosts global management actions for the service. Here, you can manage your connections to data stores and external computes, source control configuration, and trigger settings. For more information, learn about the capabilities of the [management hub](<author_management_hub.md>).

**Azure Data Factory**

![Manage linked services](<../_media/management_hub_linked_services_7ee8ff.png>)

**Synapse Analytics**

![Manage linked services](<../_media/management_hub_linked_services_7ee8ff.png>)

---

## Expressions and functions

Expressions and functions can be used instead of static values to specify many properties within the service.

To specify an expression for a property value, select **Add Dynamic Content** or click **Alt + Shift + D** while focusing on the field.

![Add Dynamic Content](<../_media/dynamic_content_1_bb750e.png>)

This opens the **Expression Builder** where you can build expressions from supported system variables, activity output, functions, and user-specified variables or parameters. 

![Expression builder](<../_media/dynamic_content_2_4af195.png>)

For information about the expression language, see [Expressions and functions](<../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>).

## Provide feedback

Select **Feedback** to comment about features or to notify Microsoft about issues with the tool:

![Feedback](<../_media/provide_feedback_0eb12f.png>)

## Related content

To learn more about monitoring and managing pipelines, see [Monitor and manage pipelines programmatically](<../11_Monitoring_Troubleshooting_and_Cost/monitor_programmatically.md>).
