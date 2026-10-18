---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_custom_event_trigger/02_Use_Data_Factory_to_create_a_custo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom event trigger to run a pipeline in Azure Data Factory - Use Data Factory to create a custom event trigger

[← Event and trigger use cases + Set up a custom topic in Event Grid](<01_Event_and_trigger_use_cases_Set_up.md>) · [Advanced filtering →](<03_Advanced_filtering.md>) · section 2/5 of [Create a custom event trigger to run a pipeline in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create a trigger in Azure Data Factory that runs a pipeline in response to a custom event published to Azure Event Grid.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to Data Factory and sign in.

1. Switch to the **Edit** tab. Look for the pencil icon.

1. Select **Trigger** on the menu and then select **New/Edit**.

1. On the **Add Triggers** page, select **Choose trigger**, and then select **+ New**.

1. Under **Type**, select **Custom events**.

   ![Screenshot that shows creating a new custom event trigger in the Data Factory UI.](<../../_media/custom_event_1_creation_0134f0.png>)

1. Select your custom topic from the Azure subscription dropdown list or manually enter the event topic scope.

   > **Note**
   > To create or modify a custom event trigger in Data Factory, you need to use an Azure account with appropriate Azure role-based access control (Azure RBAC). No other permission is required. The Data Factory service principal does *not* require special permission to your Event Grid. For more information about access control, see the [Role-based access control](#role-based-access-control) section.

1. The `Subject begins with` and `Subject ends with` properties allow you to filter for trigger events. Both properties are optional.

1. Use **+ New** to add **Event types** to filter on. The list of custom event triggers uses an OR relationship. When a custom event with an `eventType` property matches one on the list, a pipeline run is triggered. The event type is case insensitive. For example, in the following screenshot, the trigger matches all `copycompleted` or `copysucceeded` events that have a subject that begins with *factories*.

   ![Screenshot that shows the Edit trigger page to explain Event types and Subject filtering in the Data Factory UI.](<../../_media/custom_event_2_properties_cb9cb2.png>)

1. A custom event trigger can parse and send a custom `data` payload to your pipeline. You create the pipeline parameters and then fill in the values on the **Parameters** page. Use the format `@triggerBody().event.data._keyName_` to parse the data payload and pass values to the pipeline parameters.

   For a detailed explanation, see:

   - [Reference trigger metadata in pipelines](<../how_to_use_trigger_parameterization.md>)
   - [System variables in custom event trigger](<../control_flow_system_variables.md#custom-event-trigger-scope>)

   ![Screenshot that shows pipeline parameters settings.](<../../_media/custom_event_4_trigger_values_711ce9.png>)

   ![Screenshot that shows the parameters page to reference data payload in a custom event.](<../../_media/custom_event_3_parameters_abff16.png>)

1. After you enter the parameters, select **OK**.
