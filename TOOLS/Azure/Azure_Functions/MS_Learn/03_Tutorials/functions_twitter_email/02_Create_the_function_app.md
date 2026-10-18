---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/02_Create_the_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Create the function app

[← Prerequisites + Create Text Analytics resource](<01_Prerequisites_Create_Text_Analytic.md>) · [Create an HTTP-triggered function →](<03_Create_an_HTTP_triggered_function.md>) · section 2/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From the top search box, search for and select **Function app**.

1. Select **Create**.

1. Enter the following values.

    | Setting | Suggested Value | Remarks |
    | ------- | ----- | ------- |
    | Subscription | Your Azure subscription name | |
    | Resource group | **tweet-sentiment-tutorial** | Use the same resource group name throughout this tutorial. |
    | Function App name | **TweetSentimentAPI** + a unique suffix | Function application names are globally unique. Valid characters are `a-z` (case insensitive), `0-9`, and `-`. |
    | Publish | **Code** | |
    | Runtime stack | **.NET** | The function code provided for you is in C#. |
    | Version | Select the latest version number | |
    | Region | Select the region closest to you | |

1. Select **Review + create**.

1. Select **Create**.

1. Once the deployment is complete, select **Go to Resource**.
