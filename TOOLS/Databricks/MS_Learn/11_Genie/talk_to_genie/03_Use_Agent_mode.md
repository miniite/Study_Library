---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/03_Use_Agent_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Use Agent mode

[← What questions can I ask?](<02_What_questions_can_I_ask.md>) · [Define terms in a conversation →](<04_Define_terms_in_a_conversation.md>) · section 3/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent mode answers complex, exploratory questions using multi-step reasoning. To learn how Agent mode works and where it is available, see [Agent mode](<../concepts/06_Agent_mode.md#agent-mode>).

To ask questions using Agent mode:

1. Open a Genie Agent.
2. Click ![Deep research icon.](<../../_media/geniedeepresearchicon_b23bc5_5476cc.svg>) the Agent mode icon in the chat box.
3. (Optional) To get faster answers to quick questions, click ![Lightning icon.](<../../_media/lightningicon_78bdcb_64764b.svg>) the Flash (Beta) icon in the chat box. You can turn on Flash only before you send the first message in a conversation. See [Flash](<../concepts/06_Agent_mode.md#flash>).
4. Enter a question and send your prompt. Agent mode begins its research and may ask follow-up questions to clarify your intent. Agent mode responses may take longer to generate than standard Genie Agent responses. While Agent mode is reasoning, you can click **Answer now** to stop the reasoning and get an answer based on the context gathered so far. When complete, it answers with a final report containing specific findings, visualizations, and citations to research steps.
5. After the report is generated, you can send additional clarification prompts to refine your report or generate new reports on different research questions. You can provide feedback to help improve Agent mode.

### Export Agent mode reports

You can export Agent mode reports as PDF files for sharing or offline review. After Agent mode completes a report, click **![Download icon.](<../../_media/downloadicon_85d41f_e69b68.svg>) Download PDF** at the bottom right of the report to download it, including findings, visualizations, and citations.

### Request a review of an Agent mode report

As with standard Genie Agent responses, you can flag an Agent mode report for manual review and add a comment to give the agent's authors more context. Authors with at least CAN MANAGE permission can then review the report, respond to your comment, and confirm or correct it. See [Provide feedback](#feedback).
