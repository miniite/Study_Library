---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/07_Review_chats"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Review chats

[← Generate visualizations and tables](<06_Generate_visualizations_and_tables.md>) · [Share a conversation →](<08_Share_a_conversation.md>) · section 7/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Click the ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) history icon to view your chat history. A record of your threaded conversations are stored and accessible until the agent is deleted. Most users can only view their own history. Each chat thread maintains its own context, meaning early messages inform subsequent questions and responses only within that thread. Context established in one chat does not carry over to others. You can open past chats to refine your questions or insights, enabling you to build more complex analyses and gain deeper understanding over time.

To edit the name of a chat:

1. Hover over the conversation thread and click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon.
2. Enter a new name into the text field. Press enter to save the new name.

To delete a chat:

1. Hover over the thread and click the ![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) trash icon.
2. Click **Confirm and Delete Chat** to remove the chat from your history.

Note

Users with elevated privileges on the agent can view all chats. Deleting a chat from your chat history also deletes it from their history page.

To review a previous response:

1. Open the conversation by clicking its name.
2. Scroll through the history in the chat window.

   Note

   Query results persist for seven days. If the interaction you want to review is older than that, you can regenerate the response or rerun the generated SQL.
3. (Optional) **Regenerate a response**: Click the ![Regenerate response button](<../../_media/regenerate_response_abd3ad_3aa606.png>) **Regenerate** icon to reprocess your original question.
4. (Optional) **Rerun the SQL query**: Click **Show generated code**. Then, click **Run** to rerun the query without having Genie reprocess the request.
