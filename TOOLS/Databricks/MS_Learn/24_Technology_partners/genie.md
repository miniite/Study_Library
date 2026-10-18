---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie One in Microsoft Excel

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/genie)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Genie in Microsoft Excel to ask questions about your Databricks data in natural language and import the results into your spreadsheet.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/genie](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Azure Databricks Excel Add-in is not available in Azure Government or Azure China regions.

You can access [Genie One](<../11_Genie/genie_one/_index.md>) from the Azure Databricks Excel Add-in. Ask questions about your governed Azure Databricks data in natural language and bring the answers into Microsoft Excel as native rows and columns.

Genie answers questions about the governed data in your Azure Databricks workspace, not the data in your spreadsheet.

Important

Azure Databricks AI agents might generate inaccurate responses. Verify before acting on agent output.

## Prerequisites

- Verify the Excel Add-in is [set up](<connect/_index.md>).
- You have access to Genie One.

## Chat with Genie

To open the Genie One interface, click the ![Genie icon.](<../_media/sparklerectangleicon_0eb84f_4545a1.svg>) Genie icon in the top-right corner of the Azure Databricks Add-in pane in Excel.

1. Start chatting with Genie:
   - Start a new chat by typing a question or by clicking the ![New chat icon.](<../_media/newchaticon_e4cb07_ba5a3f.svg>) new chat icon.
   - Select a previous conversation from under **Recent** to continue it.
2. Ask your question in plain English.
3. Review the answer and check the citations.
4. Revisit a conversation anytime through conversation history, and delete chats you no longer need.

## Integration capabilities

### Import table results

Bring a table of Genie results directly into Excel as native rows and columns.

1. When Genie returns a table, click **Import**.
2. Enter a name for the import.
3. Select the destination for the data.
4. Click **Save and Import**.

### View conversation history

Every conversation is saved, so you can revisit past chats and their answers.

1. In the Genie One interface in the Azure Databricks Add-in pane, click the ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) conversation history icon.
2. Select the conversation you want to open.
3. Continue the conversation.

### Delete a conversation

Permanently remove conversations you no longer need. Results already imported into your spreadsheet are not affected.

1. In the Genie One interface in the Azure Databricks Add-in pane, click the ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) conversation history icon.
2. Click the delete button next to the conversation you want to delete.
