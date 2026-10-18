---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor/04_Monitor_the_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test and monitor a Genie Agent - Monitor the agent

[← Debug responses with Genie Code](<03_Debug_responses_with_Genie_Code.md>) · [Benchmarks →](<05_Benchmarks.md>) · section 4/5 of [Test and monitor a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Test a Genie Agent with real world questions, review and edit generated SQL, and monitor usage and feedback to keep the agent accurate over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent can be thought of as a long-term collaboration tool between data teams and business users. It accumulates knowledge over time rather than serving as a one-time deployment. As users ask new questions, you can refine the agent to improve coverage and accuracy.

Use the **Monitor** tab to review individual questions and responses, view user feedback, and identify responses flagged for review.

![The Monitor tab showing a list of questions and responses with filters for time, rating, user, and status.](<../../_media/monitoring_page_052a75_7e3396.png>)

The monitor tab shows all of the questions and answers that have been asked in the agent. You can filter questions by time, rating, user, or status. By monitoring the agent, users with CAN MANAGE permissions can proactively understand the queries raised by business users and how the Genie Agent responded.

Identifying the questions that Genie struggles with can help you update the Genie Agent with specific instructions to improve its responses. Click a question to open the question and response text and view the complete chat thread.

### Review usage and trends

Use the **Weekly digest** section of the **Monitor** tab to review weekly message volume, active users, and thumbs up/down feedback. To identify top usage trends and common issues, click **Analyze Agent Usage**. This launches Genie Code, which reviews the user messages, feedback, and issues from the last six months and reports on common topics, recurring issues, and suggested context improvements. Responses include citations that link back to the relevant conversations in your agent. Click a citation to open the conversation directly in the Genie Code thread.

![The Weekly digest section of the Monitoring tab showing weekly messages, users, and feedback.](<../../_media/weekly_digest_044f36_115710.png>)

### Review conversations for quality

**Genie Chat Sharing** lets agent managers review the full conversations that business users have with a Genie Agent. When a conversation is set to **Reviewable by agent managers**, users with the CAN MANAGE permission can open the conversation from the monitoring tab to review the full exchange. This allows you to assess Genie's response quality, respond to user feedback, and identify areas where additional instructions or example queries would improve accuracy. For conversations set to **Private**, agent managers can see user prompts in the monitoring tab but cannot view the full conversation or results. For more information, see [Share a conversation](<../talk_to_genie/_index.md>).

Note

Conversations created before the [conversation sharing](<../talk_to_genie/_index.md>) feature was enabled remain **Private**. Conversations created after it was enabled default to **Reviewable by agent managers**.

### Delete a conversation

Users with CAN MANAGE permission on a Genie Agent can permanently delete any conversation in the agent from the monitoring page. This removes the conversation and its messages for all users.

1. Open the Genie Agent and click the **Monitor** tab.
2. Click a conversation to open the conversation drawer.
3. Click **Delete conversation**.
4. In the confirmation dialog, click **Delete** to permanently delete the conversation, or **Cancel** to close the dialog without deleting.
