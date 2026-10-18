---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/04_Create_a_logic_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Create a logic app

[← Create an HTTP-triggered function](<03_Create_an_HTTP_triggered_function.md>) · [Connect to X →](<05_Connect_to_X.md>) · section 4/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From the top search box, search for and select **Logic Apps**.

1. Select **Add**.

1. Select **Consumption** and enter the following values.

    | Setting | Suggested Value |
    | ------- | --------------- |
    | Subscription | Your Azure subscription name |
    | Resource group | **tweet-sentiment-tutorial** |
    | Logic app name | **TweetSentimentApp** |
    | Region | Select the region closest to you, preferably the same region you selected in previous steps. |

    Accept default values for all other settings.

1. Select **Review + create**.

1. Select **Create**.

1. Once the deployment is complete, select **Go to Resource**.

1. Select the **Blank Logic App** button.

    ![Blank Logic App button](<../../_media/blank_logic_app_button_722510.png>)

1. Select the **Save** button on the toolbar to save your progress.

You can now use the Logic Apps Designer to add services and triggers to your application.
