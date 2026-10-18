---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/08_More_agent_actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - More agent actions

[← Share a Genie Agent](<07_Share_a_Genie_Agent.md>) · [Additional resources →](<09_Additional_resources.md>) · section 8/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of an agent provides the following actions.

![The agent kebab menu, showing the Export to metric view, Clone, Assign certification, Move to trash, and Send feedback options.](<../../_media/export_to_metric_view_2230d4_db461d.png>)

### Clone a Genie Agent

Cloning a Genie Agent creates a copy that includes all setup context and instructions. Cloning is useful when you want to test changes in a separate agent or reuse the original context in a new one. After an agent is cloned, the new agent is independent of the original. You can make edits and adjustments without impacting the original.

The following elements are copied to a cloned Genie Agent:

- Tables and settings
- General instructions
- Example SQL queries
- SQL functions

Existing chat threads and data from the **Monitor** tab are not copied to the new agent.

To clone a Genie Agent, do the following:

1. Open the Genie Agent you want to clone.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the agent.
3. Click **Clone**.
4. (Optional) In the **Clone** dialog, specify a new name and workspace folder location for the cloned Genie Agent.
5. Click **Clone** to create the new agent.

### Export a Genie Agent as a metric view

You can export the context from a Genie Agent as a metric view. This creates a metric view based on the data and semantic context configured in the agent.

To export a Genie Agent as a metric view, do the following:

1. Open the Genie Agent you want to export.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the agent.
3. Select **Export to metric view**.
4. Select the path for the new metric view.
5. (Optional) Click ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) on the upper-right corner of the page to open Genie Code and refine the metric view definition.
6. Click **Create**.

### Assign certification to a Genie Agent

You can mark a Genie Agent as certified or deprecated to indicate its trust or lifecycle status. Certification uses the Unity Catalog `system.certification_status` governed tag. To apply it, you must have the ASSIGN permission on that tag.

To assign certification to a Genie Agent, do the following:

1. Open the Genie Agent you want to certify.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the agent, then select **Assign certification**.
3. Select **Certified**, **Deprecated**, or **None**.
4. Click **Save**.

For more information about certification, including how to search by certification status, see [Flag data as certified or deprecated](<../../27_Unity_Catalog/certify_deprecate_data.md>).
