---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions integrates with Azure Logic Apps in the Logic Apps Designer. This integration allows you use the computing power of Functions in orchestrations with other Azure and third-party services.

This tutorial shows you how to create a workflow to analyze X activity. As tweets are evaluated, the workflow sends notifications when positive sentiments are detected.

In this tutorial, you learn to:

> [!div class="checklist"]
> * Create a Foundry Tools API Resource.
> * Create a function that categorizes tweet sentiment.
> * Create a logic app that connects to X.
> * Add sentiment detection to the logic app.
> * Connect the logic app to the function.
> * Send an email based on the response from the function.

## Sections (read in order)

1. [Prerequisites + Create Text Analytics resource](<01_Prerequisites_Create_Text_Analytic.md>)
2. [Create the function app](<02_Create_the_function_app.md>)
3. [Create an HTTP-triggered function](<03_Create_an_HTTP_triggered_function.md>)
4. [Create a logic app](<04_Create_a_logic_app.md>)
5. [Connect to X](<05_Connect_to_X.md>)
6. [Add Text Analytics sentiment detection](<06_Add_Text_Analytics_sentiment_detec.md>)
7. [Add email notifications](<07_Add_email_notifications.md>)
