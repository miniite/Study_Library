---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/05_Connect_to_X"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Connect to X

[← Create a logic app](<04_Create_a_logic_app.md>) · [Add Text Analytics sentiment detection →](<06_Add_Text_Analytics_sentiment_detec.md>) · section 5/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a connection to X so your app can poll for new tweets.

1. Search for **X** in the top search box.

1. Select the **X** icon.

1. Select the **When a new tweet is posted** trigger.

1. Enter the following values to set up the connection.

    | Setting |  Value |
    | ------- | ---------------- |
    | Connection name | **MyXConnection** |
    | Authentication Type | **Use default shared application** |

1. Select **Sign in**.

1. Follow the prompts in the pop-up window to complete signing in to X.

1. Next, enter the following values in the _When a new tweet is posted_ box.

    | Setting | Value |
    | ------- | ----- |
    | Search text | **#my-x-tutorial** |
    | How often do you want to check for items? | **1** in the textbox, and <br> **Hour** in the dropdown. You may enter different values but be sure to review the current [limitations](https://learn.microsoft.com/en-us/connectors/twitterconnector/#limits) of the X connector.  |

1. Select the **Save** button on the toolbar to save your progress.

Next, connect to text analytics to detect the sentiment of collected tweets.
