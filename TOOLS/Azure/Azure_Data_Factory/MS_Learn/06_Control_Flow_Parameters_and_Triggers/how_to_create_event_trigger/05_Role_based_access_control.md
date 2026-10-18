---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_event_trigger/05_Role_based_access_control"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a trigger that runs a pipeline in response to a storage event - Role-based access control

[← Examples of storage event triggers](<04_Examples_of_storage_event_triggers.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create a trigger that runs a pipeline in response to a storage event](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to create a trigger in Azure Data Factory or Azure Synapse Analytics that runs a pipeline in response to an event.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data Factory and Azure Synapse Analytics pipelines use Azure role-based access control (Azure RBAC) to ensure that unauthorized access to listen to, subscribe to updates from, and trigger pipelines linked to blob events are strictly prohibited.

* To successfully create a new storage event trigger or update an existing one, the Azure account signed in to the service needs to have appropriate access to the relevant storage account. Otherwise, the operation fails with the message "Access Denied."
* Data Factory and Azure Synapse Analytics need no special permission to your Event Grid instance, and you do *not* need to assign special RBAC permission to the Data Factory or Azure Synapse Analytics service principal for the operation.

Any of the following RBAC settings work for storage event triggers:

* Owner role to the storage account
* Contributor role to the storage account
* `Microsoft.EventGrid/EventSubscriptions/Write` permission to the storage account `/subscriptions/####/resourceGroups/####/providers/Microsoft.Storage/storageAccounts/storageAccountName`

Specifically:

- When you author in the data factory (in the development environment for instance), the Azure account signed in needs to have the preceding permission.
- When you publish through [continuous integration and continuous delivery](<../../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/_index.md>), the account used to publish the Azure Resource Manager template into the testing or production factory needs to have the preceding permission.

To understand how the service delivers the two promises, let's take a step back and peek behind the scenes. Here are the high-level workflows for integration between Data Factory/Azure Synapse Analytics, Storage, and Event Grid.

### Create a new storage event trigger

This high-level workflow describes how Data Factory interacts with Event Grid to create a storage event trigger. The data flow is the same in Azure Synapse Analytics, with Azure Synapse Analytics pipelines taking the role of the data factory in the following diagram.

![Diagram that shows a workflow of storage event trigger creation.](<../../_media/storage_event_trigger_5_create_subscript_80547c.png>)

Two noticeable callouts from the workflows:

* Data Factory and Azure Synapse Analytics make _no_ direct contact with the storage account. The request to create a subscription is instead relayed and processed by Event Grid. The service needs no permission to access the storage account for this step.
* Access control and permission checking happen within the service. Before the service sends a request to subscribe to a storage event, it checks the permission for the user. More specifically, it checks whether the Azure account that's signed in and attempting to create the storage event trigger has appropriate access to the relevant storage account. If the permission check fails, trigger creation also fails.

### Storage event trigger pipeline run

This high-level workflow describes how storage event trigger pipelines run through Event Grid. For Azure Synapse Analytics, the data flow is the same, with Azure Synapse Analytics pipelines taking the role of Data Factory in the following diagram.

![Diagram that shows the workflow of storage event triggering pipeline runs.](<../../_media/storage_event_trigger_6_trigger_pipeline_aa2237.png>)

Three noticeable callouts in the workflow are related to event triggering pipelines within the service:

* Event Grid uses a Push model that relays the message as soon as possible when storage drops the message into the system. This approach is different from a messaging system, such as Kafka, where a Pull system is used.
* The event trigger serves as an active listener to the incoming message and it properly triggers the associated pipeline.
* The storage event trigger itself makes no direct contact with the storage account.

  * If you have a Copy activity or another activity inside the pipeline to process the data in the storage account, the service makes direct contact with the storage account by using the credentials stored in the linked service. Ensure that the linked service is set up appropriately.
  * If you make no reference to the storage account in the pipeline, you don't need to grant permission to the service to access the storage account.

## Related content

* For more information about triggers, see [Pipeline execution and triggers](<../../04_Core_Concepts/concepts_pipeline_execution_triggers/04_Trigger_Types.md#trigger-types>).
* To reference trigger metadata in a pipeline, see [Reference trigger metadata in pipeline runs](<../how_to_use_trigger_parameterization.md>).
