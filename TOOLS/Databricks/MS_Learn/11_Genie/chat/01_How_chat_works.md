---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/01_How_chat_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - How chat works

[← overview](<_index.md>) · [Create a Genie Agent from a conversation →](<02_Create_a_Genie_Agent_from_a_conver.md>) · section 1/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you submit a question to chat:

1. It searches available Genie Agents for one relevant to your question.
2. If a matching Genie Agent is found, it uses that space to generate a response.
3. If no matching Genie Agent is found, it searches for relevant data assets to answer your question.

To give chat access to your company documents, connect external data sources such as Google Drive, SharePoint, GitHub, Glean, and Atlassian. See [Connect Genie One to external tools and sources](<../external_sources.md>).

To open chat, click **New chat** from the sidebar or use **Ask** mode in the search bar. You must have the CAN USE permission on at least one SQL warehouse to use chat.

### Select compute

Chat uses **Auto** compute by default, which automatically selects the best available SQL warehouse and is recommended for most users. To use a specific warehouse instead:

1. Click **•••** in the top right.
2. Click **Manage compute**.
3. Select your SQL warehouse.

## Manage chats in the sidebar

Your recent chats appear in the sidebar. Hover over a chat and click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to manage it:

- **Pin a chat**: Select **Pin** to keep the chat at the top of the sidebar for quick access. Pinned chats stay at the top until you unpin them.
- **Rename a chat**: Select **Rename**, enter a new name, and confirm to give the chat a clearer title.
