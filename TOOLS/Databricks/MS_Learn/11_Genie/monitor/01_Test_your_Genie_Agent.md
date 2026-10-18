---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor/01_Test_your_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test and monitor a Genie Agent - Test your Genie Agent

[← overview](<_index.md>) · [Review responses →](<02_Review_responses.md>) · section 1/5 of [Test and monitor a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Test a Genie Agent with real world questions, review and edit generated SQL, and monitor usage and feedback to keep the agent accurate over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most user interactions take place in the chat window. The best way to learn if your agent is working as you want is to test it with realistic questions that you expect your business users to ask.

![The Genie chat window showing sample questions and a text field for entering your own question.](<../../_media/new_chat_window_4f5de0_b17e0b.png>)

Sample questions configured in the agent settings appear in the chat window. Genie can also generate sample questions based on the agent's context to help users begin exploring the data. Users can click a sample question or enter their own questions in the text field at the bottom of the screen.

Responses appear above the text field. After a user enters a question, it is saved to the chat history.

To start a new conversation:

1. Click **New chat** to start a new chat. Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) to open a previous conversation.
2. Type your question into the **Ask your question…** text entry field.
