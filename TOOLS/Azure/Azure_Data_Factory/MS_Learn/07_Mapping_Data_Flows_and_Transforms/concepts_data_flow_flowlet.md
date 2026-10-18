---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_flowlet"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-flowlet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Flowlets in mapping data flow

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-flowlet)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the concepts of Flowlets in mapping data flow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-flowlet](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-flowlet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What is a flowlet?

 A flowlet is a reusable container of activities that can be created from an existing mapping data flow or started from scratch. By reusing patterns you can prevent logic duplication and apply the same logic across many mapping data flows.
 
 With flowlets you can create logic to do things such as address cleaning or string trimming. You can then map the input and outputs to columns in the calling data flow for a dynamic code reuse experience.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=18076f34-9a6b-41bb-a2a8-88b2f279307f]

## Getting started
To create a flowlet, select the new flowlet action from the mapping data flow menu options.

![Screenshot showing how to create a flowlet](<../_media/flowlet_new_menu_735d94.png>)

This creates a new flowlet where you can add in your inputs, outputs, and transformation activities.

## Flowlet design surface
The flowlet design surface is similar to the mapping data flow design surface. The primary differences are the input, output, and debugging experiences that are described below.

![Screenshot showing the flowlet design surface and the similarity with mapping data flows.](<../_media/flowlet_design_e9af22.png>)

### Flowlet input

The input of a flowlet defines the input columns expected from a calling mapping data flow. That calling mapping data flow maps columns from a stream into the columns you have defined from the input. This allows your flowlet  to perform reusable logic on columns while giving flexibility on the calling mapping data flow for which columns the flowlet applies to.

![Screenshot showing flowlet input configuration properties panel.](<../_media/flowlet_input_3eb1fb.png>)

### Flowlet output

The output of a flowlet defines the output columns that can be expected to emit to the calling mapping data flow. After any transformations are performed in your flowlet the resulting output columns will be sent to the calling mapping data flow.

![Screenshot showing flowlet output configuration properties panel.](<../_media/flowlet_output_8c3174.png>)

### Debugging a flowlet
Debugging a flowlet has a couple of differences from the mapping data flow debug experience. 

First, the preview data is only available at the output of the flowlet. To preview data, make sure to select the flowlet output and then the Preview Data tab.

![Screenshot showing Preview Data on the output in the flowlet.](<../_media/flowlet_debug_a3d66b.png>)

Second, because flowlets are dynamically mapped to inputs, in order to debug them flowlets allow users to enter test data to send through the flowlet. Under the debug settings, you should see a grid to fill out with test data that matches the input columns. Note for inputs with a large number of columns you might need to select on the full screen icon.

![Screenshot showing Debug Settings and how to enter test data for debugging.](<../_media/flowlet_debug_settings_3a1a56.png>)

## Other methods for creating a flowlet
Flowlets can also be created from existing mapping data flows. This allows users to quickly reuse logic already created.

For a single transformation activity, you can right-click the mapping data flow activity and select Create a new flowlet. This creates a flowlet with that activity and in input to match the activity's inputs.

![Screenshot showing creating a flowlet from an existing activity using the right-click menu option.](<../_media/flowlet_context_create_449558.png>)

If you have multi-select turned on, you can also select multiple mapping data flow activities. This can be done by either lassoing multiple activities by drawing a rectangle to select them or using shift+select to select multiple activities. Then you'll right-click and select Create a new flowlet.

![Screenshot showing multiple selection from existing activities.](<../_media/flowlet_context_multi_2ffe5e.png>)

## Running a flowlet inside of a mapping data flow
Once the flowlet is created, you can run the flowlet from your mapping data flow activity with the flowlet transformation. 

For more information, see [Flowlet transformation in mapping data flow | Microsoft Docs.](<data_flow_flowlet.md>)
