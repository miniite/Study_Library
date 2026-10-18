---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/06_Add_Text_Analytics_sentiment_detec"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Add Text Analytics sentiment detection

[← Connect to X](<05_Connect_to_X.md>) · [Add email notifications →](<07_Add_email_notifications.md>) · section 6/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select **New step**.

1. Search for **Text Analytics** in the search box.

1. Select the **Text Analytics** icon.

1. Select **Detect Sentiment** and enter the following values.

    | Setting | Value |
    | ------- | ----- |
    | Connection name | **TextAnalyticsConnection** |
    | Account Key | Paste in the Text Analytics account key you set aside earlier. |
    | Site URL | Paste in the Text Analytics endpoint you set aside earlier. |

1. Select **Create**.

1. Click inside the _Add new parameter_ box, and check the box next to **documents** that appears in the pop-up.

1. Click inside the _documents Id - 1_ textbox to open the dynamic content pop-up.

1. In the _dynamic content_ search box, search for **id**, and click on **Tweet id**.

1. Click inside the _documents Text - 1_ textbox to open the dynamic content pop-up.

1. In the _dynamic content_ search box, search for **text**, and click on **Tweet text**.

1. In **Choose an action**, type **Text Analytics**, and then click the **Detect sentiment** action.

1. Select the **Save** button on the toolbar to save your progress.

The _Detect Sentiment_ box should look like the following screenshot.

![Detect Sentiment settings](<../../_media/detect_sentiment_6e8bfd.png>)

## Connect sentiment output to function endpoint

1. Select **New step**.

1. Search for **Azure Functions** in the search box.

1. Select the **Azure Functions** icon.

1. Search for your function name in the search box. If you followed the guidance above, your function name begins with **TweetSentimentAPI**.

1. Select the function icon.

1. Select the **TweetSentimentFunction** item.

1. Click inside the _Request Body_ box, and select the _Detect Sentiment_ **score** item from the pop-up window.

1. Select the **Save** button on the toolbar to save your progress.

## Add conditional step

1. Select the **Add an action** button.

1. Click inside the _Control_ box, and search for and select **Control** in the pop-up window.

1. Select **Condition**.

1. Click inside the _Choose a value_ box, and select the _TweetSentimentFunction_ **Body** item from the pop-up window.

1. Enter **Positive** in the _Choose a value_ box.

1. Select the **Save** button on the toolbar to save your progress.
