---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/05_Step_3_Improve_quality"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Step 3: Improve quality

[← Step 2: Test your agent](<04_Step_2_Test_your_agent.md>) · [Manage knowledge sources →](<06_Manage_knowledge_sources.md>) · section 5/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Knowledge Assistant can adjust the agent's behavior based on natural language feedback. Gather feedback from experts through the configuration page to improve your agent's quality. Collecting labeled data for your agent can improve its quality and behavior.

In the **Examples** tab, add questions your users ask or questions your agent has previously gotten wrong. Alternatively, you can import labeled data directly from a Unity Catalog table.

1. Add questions to label:

   1. Click **+ Add** to add a question.
   2. In the **Add a question** modal, enter your question.
   3. Click **Add**. The question should appear in the UI.
   4. Repeat until you’ve added all the questions you want to evaluate.
   5. To delete a question, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then **Delete**.
2. After you've finished adding your questions, you can share the agent with others to review to help you build a high-quality labeled dataset. In the upper right corner, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to [manage permissions](#permissions).

   In order for experts to access and provide feedback, you need to grant them the following permissions:

   - CAN\_MANAGE permission from the agent configuration page
3. Share a link to your Knowledge Assistant configuration page to gather feedback from experts.
4. To label data, click on a question and add **Guidelines** in the pane that appears. Guidelines apply right after they are saved.
5. Test the agent again in the configuration page or AI Playground to see its improved performance. If needed, add more questions and guidelines to continue improving the behavior.

### (Optional) Import and export labeled data

To import new questions and feedback directly from a Unity Catalog table:

1. Click **Import**.
2. In the **Source** field, select the Unity Catalog table containing the labeled data.

   The table must have the following schema:

   - `eval_id`: `string`
   - `request`: `string`
   - `guidelines`: `array`
     - `items`: `string`
   - `metadata`: `string`
   - `tags`: `string`
3. Click **Import**.

New questions and guidelines are merged into the labeled data table on the right.

To export labeled data as a Unity Catalog table:

1. Click **Export**.
2. In the **Schema** field, select the Unity Catalog schema location to save the data to.
3. In the **Table name** field, enter a name for the table.
4. Click **Export**.

A new table is created with the labeled data.
