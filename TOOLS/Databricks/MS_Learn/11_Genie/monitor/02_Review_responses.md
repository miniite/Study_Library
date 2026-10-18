---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor/02_Review_responses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test and monitor a Genie Agent - Review responses

[← Test your Genie Agent](<01_Test_your_Genie_Agent.md>) · [Debug responses with Genie Code →](<03_Debug_responses_with_Genie_Code.md>) · section 2/5 of [Test and monitor a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Test a Genie Agent with real world questions, review and edit generated SQL, and monitor usage and feedback to keep the agent accurate over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Responses are typically delivered as natural language answers to the questions and a table showing the relevant result set. When Genie detects that a visualization could improve response clarity, it also returns a visualization. The precise response structure varies based on the question. If a SQL query was generated to answer the question, it is included in the response.

![An example response with visualization, feedback, and other options is shown.](<../../_media/example_response_f995ec_936111.png>)

Note

Like other large language models (LLMs), Genie can exhibit non-deterministic behaviors. This means that you might occasionally receive different outputs when submitting the same prompt multiple times. Providing example SQL queries that Genie can learn from can help make Genie more consistent. See  [Add example SQL queries and functions](<../tune_quality/_index.md>).

### Response feedback

Each response prompts the user to answer **Is this correct?**. Users can respond in one of the following ways:

- **Yes:** Confirms the response appears accurate.
- **Fix it:** Flags the response as incorrect. Users can select from common issues or enter their own explanation. They can then:
  - Click **Submit and try again** to regenerate the response using the provided feedback.
  - Click **Submit** to send the feedback without regenerating the response.
- **Request review:** Flags the response for manual review. Users can add an optional comment to give you additional context.

As an editor, you can view feedback and flagged responses in the Genie interface. Your Genie Agent's behavior does not change based on user feedback alone. You should use feedback to identify improvement opportunities or respond directly to user questions. Databricks recommends encouraging users to provide feedback on the agent using this mechanism.

Business users can view updates to the questions they've marked for review on their **Monitor** page.
Users with at least CAN MANAGE permission on the Genie Agent can review the specific exchange, comment on the request, and confirm or correct the response. They can access feedback and review requests on the monitoring page. Then you can use that feedback to tune responses and iterate on your agent. See [Monitor the agent](#history).

### Other response actions

For responses that include generated SQL, additional options allow you to interact with the returned data.

- **Copy CSV:** Agent users can download up to approximately 1GB of results data as a CSV. The final file download size might be slightly more or less than 1GB, as the 1GB limit is applied to an earlier step than the final file download. To download results, click the download icon in the response.
- **Show code:** Click **Show code** to view the generated query. This can be useful for troubleshooting unreliable responses. See  [Edit and save queries](#edit-save-queries).
- **The ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu:** Access the following actions:

  - **Copy CSV**: Copy the response CSV to your clipboard.
  - **Add as instruction:** For interactions that might be useful for teaching Genie how to answer similar questions, click **Add as instruction**. This opens the UI for saving example SQL queries, populated with the question and generated SQL. You can leave the example as written, or edit and save to make changes. See  [Add example SQL queries and functions](<../tune_quality/_index.md>).
  - **Add as benchmark**: Add the question as a benchmark question. See [Benchmarks](#benchmarks).
  - **Refresh data**: Refresh the data by running the previously generated query.
  - **Regenerate response**: Submit the question again and have Genie regenerate the response.

## Edit and save queries

Genie's SQL queries can be reviewed for accuracy and edited as necessary. Genie Agent authors typically know the domain and data that allows them to recognize when Genie is generating an incorrect answer. Often, errors can be fixed with a small amount of manual tuning to the generated SQL query. Click **Show generated code** to inspect the query and view the generated SQL for any response.

You can edit the generated SQL statement to correct it if you have CAN EDIT or greater privileges on the Genie Agent. After you've made your corrections, run the query. Then, you can save it as an instruction to teach Genie how to answer in the future. To save your edited query, click **Add as instruction**.
