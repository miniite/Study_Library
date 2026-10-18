---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust/02_Storage_and_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety - Storage and access

[← Data sent to the models](<01_Data_sent_to_the_models.md>) · [Code execution and accuracy →](<03_Code_execution_and_accuracy.md>) · section 2/5 of [Databricks AI assistive features trust and safety](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Where are responses from AI assistive features stored?

Genie Agent responses and approved AI-generated comments are stored in the Databricks control plane database. The control plane database is AES-256 bit encrypted.

Genie Code chat history is stored in the same place as other [notebook content](<../../25_Administration/notebook_results.md>).

Genie One chat conversations are stored in the Databricks control plane database, which is AES-256 bit encrypted.

### Who can see my chat history with Genie?

You can view your own Genie Code chats. Admins can view the chat if they have a direct link. When you share a chat, recipients can view it. See [Share a chat](<../navigate_genie_code/_index.md>).

Genie Agent managers can see other users’ messages, but not their query results. Conversations with Genie Agents follow [conversation sharing settings](<../talk_to_genie/_index.md>).

You can view your own Genie One chats. When you share a chat, recipients can view it as read-only. You can share a Genie One chat with anyone in your account, or make it private again. See [Share a chat](<../chat/_index.md>).
