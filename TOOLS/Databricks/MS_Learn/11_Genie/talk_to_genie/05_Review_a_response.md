---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/05_Review_a_response"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Review a response

[← Define terms in a conversation](<04_Define_terms_in_a_conversation.md>) · [Generate visualizations and tables →](<06_Generate_visualizations_and_tables.md>) · section 5/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie uses the provided context and instructions to interpret your question and typically returns a brief natural language response. It may also ask clarifying questions before providing a final answer.

If the response includes a generated SQL query, the output can include the following components:

- **Analysis**: Expand this section to see how Genie interpreted your prompt. The analysis includes several components:

  - **Understanding the question**: Shows how Genie interpreted your question and the key terms it identified.
  - **Found relevant data**: When applicable, shows the specific tables or data sources Genie identified as relevant to your question.
  - **Referenced SQL example**: When applicable, displays a relevant SQL example that Genie used as a reference.
  - **Thinking steps**: Outlines the logical steps that led to the SQL query used to generate the results. These steps explain the SQL logic in plain language to help non-technical users understand and build trust in how answers are generated.

  Reviewing this section can help confirm whether the results align with your intended purpose.

  ![Genie thinking steps showing plain language explanation of SQL logic](<../../_media/thinking_steps_db2f04_430420.png>)
- **Summary**: Genie automatically generates a natural language summary of the SQL execution results, making the response easier to interpret and more conversational.
- **Result table**: Displays the results from the generated query in table format. Click **Show code** to inspect the query Genie generated.
- **Associated visualizations**: When applicable, Genie generates a visualization of the result set. To edit the visualization, see [Edit visualizations](#edit-vis).
- **Applied filters**: Shows any filters applied to the data. You can edit these values to change the result set.

![An example response with visualization, feedback, and other options is shown.](<../../_media/example_response_f995ec_936111.png>)

### Provide feedback

Users with CAN MANAGE permissions can monitor all user interactions within a Genie Agent. They can review questions, responses, and submitted feedback, and respond directly to users when a response is marked for review. Your feedback helps improve the agent and clarify user intent, so it's important to use the built-in tools to assess response quality.

Note

Feedback is visible to users with CAN MANAGE permissions. Genie does not automatically learn or change its behavior in response to feedback.

Positive feedback on responses that join tables or use SQL expressions can prompt Genie to suggest new SQL snippets (such as measures, joins, or filters) to agent managers for review and approval. To improve future responses in other ways, request a review and include specific corrections or additional context for an agent editor.

To provide feedback on a response, choose one of the following options:

- **Yes:** Select **Yes** if the response appears accurate.
- **Fix it:** Select **Fix it** if the response is incorrect. A list of common issues appears. Choose reasons that describe why you think the response is incorrect or enter your own in the text field. Then do one of the following:
  - Click **Submit and try again** to provide feedback and regenerate the response. Genie tries to use your feedback to help generate a new response.
  - Click **Submit** to report the issue without regenerating the response.
- **Request review:** Select this option to flag the response for manual review. Optionally, add a comment to give editors additional context.

### Trusted assets

In Chat mode, when Genie answers using a trusted asset, it found a query or function that an agent editor included in the agent's instructions. This means an editor anticipated your question, or something similar, and wrote a SQL query or registered a Unity Catalog function to answer it. You can learn more about the query or function by clicking **Show more** in the response.

Trusted functions: Clicking **Show more** displays the comments provided by the function creator. These comments typically include an explanation of what the function is designed to do and sample questions it is meant to answer. If a parameter was passed to the function, the parameter value is also shown.

Trusted queries: Clicking **Show more** reveals the parameter value used to generate the response. You can enter a new value and rerun the query to adjust the response.

Note

Occasionally, Genie can match your question to an incorrect function or query. Review the details to check that the provided answer corresponds to your question.

### Suggested follow-up questions

After each response, Genie uses agent instructions and conversation context to generate suggested follow-up questions. These suggestions guide you through a comprehensive line of questioning, helping you uncover key aspects of your data that you might not have thought to ask about. Click a suggested follow-up question to get a response.

![Suggested follow-up questions appear below a Genie response.](<../../_media/text_follow_up_qs_a4922b_126d85.png>)
