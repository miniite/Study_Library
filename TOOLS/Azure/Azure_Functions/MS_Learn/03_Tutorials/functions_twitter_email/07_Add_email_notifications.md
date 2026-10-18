---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/07_Add_email_notifications"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Add email notifications

[← Add Text Analytics sentiment detection](<06_Add_Text_Analytics_sentiment_detec.md>) · [overview ↑](<_index.md>) · section 7/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Under the _True_ box, select the **Add an action** button.

1. Search for and select **Office 365 Outlook** in the text box.

1. Search for **send** and select **Send an email** in the text box.

1. Select the **Sign in** button.

1. Follow the prompts in the pop-up window to complete signing in to Office 365 Outlook.

1. Enter your email address in the _To_ box.

1. Click inside the _Subject_ box and click on the **Body** item under _TweetSentimentFunction_. If the _Body_ item isn't shown in the list, click the **See more** link to expand the options list.

1. After the _Body_ item in the _Subject_, enter the text **Tweet from:**.

1. After the _Tweet from:_ text, click on the box again and select **User name** from the _When a new tweet is posted_ options list.

1. Click inside the _Body_ box and select **Tweet text** under the _When a new tweet is posted_ options list. If the _Tweet text_ item isn't shown in the list, click the **See more** link to expand the options list.

1. Select the **Save** button on the toolbar to save your progress.

The email box should now look like this screenshot.

![Email notification](<../../_media/email_notification_fe96d4.png>)

## Run the workflow

1. From your X account, tweet the following text: **I'm enjoying #my-x-tutorial**.

1. Return to the Logic Apps Designer and select the **Run** button.

1. Check your email for a message from the workflow.

## Clean up resources

To clean up all the Azure services and accounts created during this tutorial, delete the resource group.

1. Search for **Resource groups** in the top search box.

1. Select the **tweet-sentiment-tutorial**.

1. Select **Delete resource group**

1. Enter **tweet-sentiment-tutorial** in the text box.

1. Select the **Delete** button.

Optionally, you may want to return to your X account and delete any test tweets from your feed.

## Next steps

> [!div class="nextstepaction"]
> [Create a serverless API using Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-serverless-api)
