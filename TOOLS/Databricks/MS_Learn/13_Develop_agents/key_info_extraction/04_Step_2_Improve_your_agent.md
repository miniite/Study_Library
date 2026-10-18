---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/04_Step_2_Improve_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - Step 2: Improve your agent

[← Step 1: Configure your agent](<03_Step_1_Configure_your_agent.md>) · [Step 3: Use your agent →](<05_Step_3_Use_your_agent.md>) · section 4/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the **Build** tab, review sample outputs to help you refine your schema definition and add instructions for better results.

1. On the left, review sample responses and provide feedback to tune your agent. These samples are based on your current agent configuration.

   1. Click on a row to review the full input and response.
   2. At the bottom, next to **Is this response correct?**, provide feedback by selecting either **![Thumbs up icon.](<../../_media/thumbsupicon_88af03_748b4b.svg>) Yes** or **![Thumbs down icon.](<../../_media/thumbsdownicon_e32096_e94b48.svg>) Fix it**. For **Fix it** feedback, provide additional details on how the agent should change its response, and then click **![Check icon.](<../../_media/checkicon_479abb_448b1e.svg>) Save**.
   3. After you've finished reviewing all responses, click **![Check icon.](<../../_media/checkicon_479abb_448b1e.svg>) Yes, update agent**. Or, you can click **Save feedback and update** after reviewing at least three responses.
2. On the right, under **Output fields**, refine the descriptions for your extraction schema fields. These descriptions are what the agent relies on to understand what you want to extract. Use the sample responses on the left to help you refine the schema definition.

   1. For each field, review and edit the schema definition as needed. Use the sample responses on the left to help you refine these descriptions.
   2. To edit the field name and type, click **![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) Edit field**.
   3. To add a new field, click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Add new field**. Enter the name, type, and description, and click **Confirm**.
   4. To remove a field, click **![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) Remove field**.
   5. Click **Save and update** to update your agent configuration.
3. (Optional) On the right, under **Instructions**, enter any global instructions for your agent. These instructions apply to all extracted elements. Click **Save and update** to apply the instructions.
4. New sample responses are generated on the left side. Review these updated responses and continue to refine your agent configuration until the responses are satisfactory.
