---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/08_Share_a_conversation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Share a conversation

[← Review chats](<07_Review_chats.md>) · [Best practices for using a Genie Agent →](<09_Best_practices_for_using_a_Genie_A.md>) · section 8/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share individual Genie conversations to collaborate with teammates or allow agent managers to review your results. Shared conversations are live references. Updates you make to the conversation, such as new messages and edited visualizations, are visible to anyone with access to the shared link. Recipients can forward the link but cannot change the conversation's sharing settings.

### Set conversation sharing setting

Each conversation has a sharing setting that controls who can view it. To change the setting, do the following:

1. Click the ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) history icon to open your chat history.
2. In the **Past chats** panel, hover over the conversation, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu, and select **Share**.

   Note

   This **Share** option sets who can view the conversation. It is separate from the **Share** button at the top of the Genie Agent, which manages [permissions on the agent](<../set_up/07_Share_a_Genie_Agent.md#share-a-genie-agent>) itself.
3. Select one of the following sharing levels:

   - **Private**: Only you can view the full conversation. Agent managers can see your message prompts in the monitoring tab but cannot view your results.
   - **Reviewable by agent managers**: Agent managers can review the full conversation from the monitoring tab to assess response quality. This is the default setting for all new conversations.
   - **All account users**: Anyone in your Azure Databricks account can view the conversation.

Note

New conversations default to **Reviewable by agent managers**. Conversations created before conversation sharing was available remain **Private**.

![Genie conversation sharing settings.](<../../_media/share_genie_chat_dd772f_8bd135.png>)

### Get a shareable link

To get a shareable link, click **![Share icon.](<../../_media/shareicon_cf8f5d_a4941d.svg>) Share** at the bottom right of the conversation and click **![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) Copy link**.
