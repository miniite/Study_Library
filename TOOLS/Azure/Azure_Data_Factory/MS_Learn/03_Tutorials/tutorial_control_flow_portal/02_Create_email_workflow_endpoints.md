---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow_portal/02_Create_email_workflow_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data and send email notifications on success and failure - Create email workflow endpoints

[← Prerequisites](<01_Prerequisites.md>) · [Create a data factory →](<03_Create_a_data_factory.md>) · section 2/6 of [Copy data and send email notifications on success and failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to control flow of data in Azure Data Factory pipeline by using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To trigger sending an email from the pipeline, you use [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/data-factory/../logic-apps/logic-apps-overview) to define the workflow. For more information about creating a logic app workflow, see [Create an example Consumption logic app workflow](https://learn.microsoft.com/en-us/azure/data-factory/../logic-apps/quickstart-create-example-consumption-workflow).

### Success email workflow
Create a Consumption logic app workflow named `CopySuccessEmail`. Add the Request trigger named **When an HTTP request is received**, and add the **Office 365 Outlook** action named **Send an email**. If prompted, sign in to your Office 365 Outlook account.

![Shows a screenshot of the Success email workflow.](<../../_media/success_email_workflow_7d3dad.png>)

For the Request trigger, fill in the **Request Body JSON Schema** box with the following JSON:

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

The Request trigger in the workflow designer should look like the following image:

![Shows a screenshot of the workflow designer with Request trigger.](<../../_media/logic_app_designer_request_d60936.png>)

For the **Send an email** action, customize how you wish to format the email, utilizing the properties passed in the request Body JSON schema. Here is an example:

![Shows a screenshot of the workflow designer with the action named Send an email.](<../../_media/send_email_action_2_94a07f.png>)

Save the workflow. Make a note of your HTTP Post request URL for your success email workflow:

```
//Success Request Url
https://prodxxx.eastus.logic.azure.com:443/workflows/000000/triggers/manual/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=000000
```

### Fail email workflow
Follow the same steps to create another logic app workflow named `CopyFailEmail`. In the Request trigger, the **Request Body JSON schema** value is the same. Change the format of your email like the `Subject` to tailor toward a failure email. Here is an example:

![Shows a screenshot of the workflow designer with the fail email workflow.](<../../_media/fail_email_workflow_2_9284a7.png>)

Save the workflow. Make a note of your HTTP Post request URL for your failure email workflow:

```
//Fail Request Url
https://prodxxx.eastus.logic.azure.com:443/workflows/000000/triggers/manual/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=000000
```

You should now have two workflow URLs:

```
//Success Request Url
https://prodxxx.eastus.logic.azure.com:443/workflows/000000/triggers/manual/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=000000

//Fail Request Url
https://prodxxx.eastus.logic.azure.com:443/workflows/000000/triggers/manual/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=000000
```
