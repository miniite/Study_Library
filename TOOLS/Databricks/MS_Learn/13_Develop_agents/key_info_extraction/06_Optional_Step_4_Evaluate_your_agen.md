---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/06_Optional_Step_4_Evaluate_your_agen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - (Optional) Step 4: Evaluate your agent

[← Step 3: Use your agent](<05_Step_3_Use_your_agent.md>) · [Manage permissions →](<07_Manage_permissions.md>) · section 6/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To ensure you've built a high-quality agent, run an evaluation and review the resulting quality report.

1. Switch to the **Quality** tab.
2. Click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Run evaluation**.
3. On the **New Evaluation** pane that slides out, configure the evaluation:

   1. Select the evaluation run name. You can choose to use a generated name or to provide a custom name.
   2. Select the evaluation dataset. You can choose to use the same source dataset used to build your agent or provide a custom evaluation dataset using labeled or unlabelled data.
4. Click **Start evaluation**.
5. After your evaluation run completes, review the quality report:

   - A **Summary** view is shown by default. Review the overall quality, cost, throughput, and summary report of the evaluation metrics. Click ![Info book icon.](<../../_media/infobookicon_f80f9b_dcaf0b.svg>) next to the schema field to see how that field is evaluated.

     ![Summary view of the evaluation report.](<../../_media/abie_summary_eval_3f9d8b_f3abb8.png>)
   - Switch to the **Detailed** view for additional details. This view shows each request and the evaluation score for each metric. Click into a request to see additional details, such as the input, output, assessments, traces, and linked prompts. You can also edit the request's assessments and provide additional feedback.

     ![Detailed view of the evaluation report.](<../../_media/abie_detailed_eval_a9b95e_56fd9b.png>)

## Query the agent endpoint

On the agent page, click **![Model serving icon.](<../../_media/cloudmodelicon_467e16_1b6d44.svg>) See Agent status** in the upper-right to get your deployed agent endpoint and see endpoint details.

There are multiple ways to query the created agent endpoint. Use the code examples provided in AI Playground as a starting point:

1. On the agent page, click **Use**.
2. Click **Open in playground**.
3. From Playground, click **Get code**.
4. Choose how you want to use the endpoint:
   - Select **Apply on data** to create a SQL query that applies the agent to a specific table column.
   - Select **Curl API** for a code example to query the endpoint using curl.
   - Select **Python API** for a code example to interact with the endpoint using Python.
