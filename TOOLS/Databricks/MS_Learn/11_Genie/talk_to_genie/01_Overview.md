---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Overview

[← overview](<_index.md>) · [What questions can I ask? →](<02_What_questions_can_I_ask.md>) · section 1/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie provides a conversational interface for querying your data using natural language. It uses AI tailored to your organization's business terminology and data and can incorporate user feedback to refine responses over time.

Genie offers the following key capabilities:

- Enables users to ask natural language questions to query enterprise data directly.
- Provides relevant responses derived directly from organizational data.
- Supports self-service to address questions beyond the scope of dashboards and reports, without requiring advanced tools or expertise.

The Genie Agent UI includes the following areas:

![The Genie Agent UI.](<../../_media/user_view_e74712_410a48.png>)

- **![New chat icon.](<../../_media/newchaticon_e4cb07_ba5a3f.svg>) New chat:** Use the chat window to ask questions and read Genie's responses. It is open by default when you open a Genie Agent.
- **![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) Chat history:** Your conversations are saved in threaded chat history. Each chat thread maintains context about previous questions.
- **![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) Context** Shows information about the Genie Agent across three tabs:
  - **About**: Owner, tags, description, and common questions.
  - **Data**: Tables selected for the agent. Expand each table to view column names and descriptions. Click the ![New Tab Icon](<../../_media/open_in_new_tab_4e1ec5_fef611.png>) button to view table details in Catalog Explorer. To learn more, see [What is Catalog Explorer?](<../../06_Data_guides/catalog_explorer.md>).
  - **Instructions**: Text instructions, joins, common SQL expressions, and SQL queries and functions.
- **![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) Share:** Get a shareable link to a Genie Agent.
- **Monitoring** (accessed via the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu): Shows individual Genie interactions, not threaded by topic. You can rate responses or request reviews from someone with elevated permissions on the agent. Quality ratings and review correspondence appear in the history tab.

Think of Genie as a new employee who improves with clear guidance and consistent feedback. When it answers incorrectly, it's helpful to ask Genie follow-up questions and clarifications to enhance Genie's understanding within that conversation. It's also crucial to provide specific feedback that agent managers can use to refine Genie's overall knowledge and instructions, which helps develop a more reliable Genie Agent for all conversations.

## Start a new chat

Click an example question or enter a new question to start a conversation. Each conversation thread maintains its context, letting you build on previous questions. For example, if you ask, “Show me sales by product line,” you can refine results in the same thread by adding, “Only for July 2024.”

Note

Context from earlier conversations in a thread is used to inform later conversations in the same thread. This context does not carry over to other chats.

Click the **![New chat icon.](<../../_media/newchaticon_e4cb07_ba5a3f.svg>)** New chat button to start a new conversation. By default, the thread is named with the initial prompt.
