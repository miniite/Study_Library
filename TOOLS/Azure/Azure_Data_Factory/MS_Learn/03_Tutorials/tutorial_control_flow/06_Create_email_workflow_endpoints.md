---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow/06_Create_email_workflow_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branching and chaining activities in a Data Factory pipeline - Create email workflow endpoints

[← Create a C# class: EmailRequest](<05_Create_a_C_class_EmailRequest.md>) · [Fail email workflow →](<07_Fail_email_workflow.md>) · section 6/11 of [Branching and chaining activities in a Data Factory pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to control flow of data in Azure Data Factory by branching and chaining activities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To trigger sending an email, you use [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/data-factory/../logic-apps/logic-apps-overview) to define the workflow. For more information, see [Create an example Consumption logic app workflow](https://learn.microsoft.com/en-us/azure/data-factory/../logic-apps/quickstart-create-example-consumption-workflow).

### Success email workflow

In the [Azure portal](https://portal.azure.com), create a logic app workflow named `CopySuccessEmail`. Add the Request trigger named **When an HTTP request is received**. In the Request trigger, fill in the **Request Body JSON schema** box with the following JSON:

```json
{
    "properties": {
        "dataFactoryName": {
            "type": "string"
        },
        "message": {
            "type": "string"
        },
        "pipelineName": {
            "type": "string"
        },
        "receiver": {
            "type": "string"
        }
    },
    "type": "object"
}
```

Your workflow looks something like the following example:

![Success email workflow](<../../_media/success_email_workflow_trigger_bb6ab1.png>)

This JSON content aligns with the `EmailRequest` class you created in the previous section.

Add the **Office 365 Outlook** action named **Send an email**. For this action, customize how you wish to format the email, using the properties passed in the request **Body** JSON schema. Here's an example:

![Workflow designer with the action named Send an email.](<../../_media/customize_send_email_action_b82c57.png>)

After you save the workflow, copy and save the **HTTP POST URL** value from the trigger.
