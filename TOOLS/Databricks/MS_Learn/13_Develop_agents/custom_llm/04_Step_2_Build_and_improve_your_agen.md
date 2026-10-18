---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/04_Step_2_Build_and_improve_your_agen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - Step 2: Build and improve your agent

[← Step 1: Configure your agent](<03_Step_1_Configure_your_agent.md>) · [(Optional) Optimize your agent →](<05_Optional_Optimize_your_agent.md>) · section 4/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the **Build** tab, review recommendations to improve your agent, review sample model outputs, and adjust your task instructions and evaluation criteria.

1. In the **Recommendation** pane, Databricks provides recommendations to help you optimize and evaluate sample responses as good or bad.

   1. Review the Databricks recommendations for optimizing agent performance.
   2. Provide feedback to improve responses. For each response, answer **Is this a good response?** with **Yes** or **No**. If **No**, provide optional feedback on the response and click **Save** to move onto the next one.
   3. You can also choose to **Dismiss** the recommendation.
2. On the right, under **Guidelines**, set clear guidelines to help your agent produce the right output. These will also be used to automatically evaluate quality.

   1. Review suggested guidelines. The guideline suggestions are automatically inferred to help you optimize your agent. You can refine them or delete them.
   2. Custom LLM may propose additional guidelines. Select **Accept** to add the new guideline, **Reject** to reject it, or click into the text to edit the guideline first.
   3. To add your own guidelines, click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Add**.
   4. Click **Save and update** to update the agent.
3. (Optional) On the right side, under **Instructions**, describe your task. Add any additional instructions for the agent to follow when generating its responses. Click **Save and update** to apply the instructions.
4. After you update the agent, new sample responses are generated. Review and provide feedback on these responses.

## Step 3: Evaluate your agent

A quality report containing a small set of evaluation results is automatically generated from your guidelines. Review this report in the **Quality** tab.

Each accepted guideline is used as an evaluation metric. For each generated request, the response is evaluated using the guidelines and given a pass/fail assessment. These assessments are used to generate the evaluation scores shown at the top. Click an evaluation result to see the full details.

Use the quality report to help you decide if the agent needs further optimization.
