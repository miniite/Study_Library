---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/01_Prerequisites_Create_Text_Analytic"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Prerequisites + Create Text Analytics resource

[← overview](<_index.md>) · [Create the function app →](<02_Create_the_function_app.md>) · section 1/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

* An active [X](https://x.com/) account.
* An [Outlook.com](https://outlook.com/) account (for sending notifications).

> **Note**
> If you want to use the Gmail connector, only G-Suite business accounts can use this connector without restrictions in logic apps. If you have a Gmail consumer account, you can use the Gmail connector with only specific Google-approved apps and services, or you can [create a Google client app to use for authentication in your Gmail connector](https://learn.microsoft.com/en-us/connectors/gmail/#authentication-and-bring-your-own-application). <br><br>For more information, see [Data security and privacy policies for Google connectors in Azure Logic Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../connectors/connectors-google-data-security-privacy-policy).

The Foundry Tools APIs are available in Azure as individual resources. Use the Text Analytics API to detect the sentiment of posted tweets.

1. Sign in to the [Azure portal](https://portal.azure.com/).

1. Select **Create a resource** in the upper left-hand corner of the Azure portal.

1. Under _Categories_, select **AI + Machine Learning**

1. Under _Text Analytics_, select **Create**.

1. Enter the following values in the _Create Text Analytics_ screen.

    | Setting | Value | Remarks |
    | ------- | ----- | ------- |
    | Subscription | Your Azure subscription name | |
    | Resource group | Create a new resource group named **tweet-sentiment-tutorial** | Later, you delete this resource group to remove all the resources created during this tutorial. |
    | Region | Select the region closest to you | |
    | Name | **TweetSentimentApp** | |
    | Pricing tier | Select **Free F0** | |

1. Select **Review + create**.

1. Select **Create**.

1. Once the deployment is complete, select **Go to Resource**.

## Get Text Analytics settings

With the Text Analytics resource created, you'll copy a few settings and set them aside for later use.

1. Select **Keys and Endpoint**.

1. Copy **Key 1** by clicking on the icon at the end of the input box.

1. Paste the value into a text editor.

1. Copy the **Endpoint** by clicking on the icon at the end of the input box.

1. Paste the value into a text editor.
