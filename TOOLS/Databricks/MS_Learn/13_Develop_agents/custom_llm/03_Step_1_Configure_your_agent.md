---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/03_Step_1_Configure_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - Step 1: Configure your agent

[← Requirements](<02_Requirements.md>) · [Step 2: Build and improve your agent →](<04_Step_2_Build_and_improve_your_agen.md>) · section 3/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **Build** tab, click **Show an example >** to expand an example input and model response for a Custom LLM agent.

In the pane below, configure your agent:

1. Under **Describe your task**, enter a clear and detailed description of your specialization task, including its purpose and desired outcome.
2. Provide a labeled dataset, an unlabeled dataset, or a few examples to use to create your agent.

   If you want to use PDFs, convert them to a Unity Catalog table first. See [Use PDFs in Custom LLM](#pdf).

   The following data types are supported: `string`, `int`, and `double`.

   ### Labeled dataset

   If you select **Labeled dataset**:

   ![CL: select labeled dataset.](<../../_media/ai_builder_t2t_labeled_dataset_575e31_b6d6a1.png>)

   1. Under **Select dataset as UC table**, click **Browse** to select the table in Unity Catalog you want to use. The table name cannot contain any special characters (such as `-`).

      The following is an example:

      `main.model_specialization.customer_call_transcripts`
   2. In the **Input column** field, select the column you want to use as your input text. The dropdown menu is automatically populated with columns from your selected table.
   3. In the **Output column**, select the column you want to provide as an example output for the expected transformation. Providing this data helps configure your agent to more accurately adapt to your domain-specific needs.

   ### Unlabeled dataset

   If you select **Unlabeled dataset**:

   1. Under **Select dataset as UC table**, click **Browse** to select the table in Unity Catalog you want to use. The table name cannot contain any special characters (such as `-`).
   2. In the **Input column** field, select the column you want to use as your input text. The dropdown menu is automatically populated with columns from your selected table.

   ### A few examples

   If you select **A few examples**:

   1. Provide at least 3 examples of inputs and expected outputs for your specialization task. Providing high-quality examples helps configure your specialization agent to better understand your requirements.
   2. To add more examples, click **+ Add.**
   3. Under **Agent destination**, select the Unity Catalog schema where you'd like Custom LLM to help you create a table with evaluation data. You must have CREATE REGISTERED MODEL and CREATE TABLE permissions to this schema.
3. Name your agent.
4. Click **Create agent**.
