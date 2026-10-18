---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/06_Configure_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Configure settings

[← Manage data objects](<05_Manage_data_objects.md>) · [Share a Genie Agent →](<07_Share_a_Genie_Agent.md>) · section 6/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customize your Genie Agent by configuring additional settings. Click **Configure** > **Settings** to access the following settings:

- **Title**: The title appears in the workspace browser with other workspace objects. Choose a title that will help end users discover your Genie Agent.
- **Default warehouse**: This compute resource powers the SQL statements generated in the Genie Agent. When you save a warehouse selection, your compute credentials are embedded into the Genie Agent to provide warehouse access for all users. These embedded credentials grant access to the warehouse only. Data access is always evaluated using each end user's own Unity Catalog permissions. You must have at least CAN EDIT permissions on the agent to change the warehouse. If a different author changes the warehouse later, their compute credentials are embedded instead. A Genie Agent can use a pro or serverless SQL warehouse. For optimal performance, Databricks recommends using a serverless SQL warehouse.
- **Tags**: Use tags to organize and categorizeGenie Agents for easier management. See [Add tags](#tags).
- **Thumbnail**: Add a thumbnail image to the Genie Agent. Thumbnails appear on the Genie Agent's initial chat page and in Genie One.
- **Description**: Users see the description when they open the Genie Agente. Use this text area to describe the agent's purpose. The description field supports Markdown formatting so that you can style your text and supply links to helpful context and references. For more information on markdown syntax, see the [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/#basic-syntax).
- **Common questions**: Common questions are optional examples of the types of questions users can ask. They appear on the agent's chat landing page and can be added during creation or later from the agent's **Settings**. Author-defined common questions take priority and appear first. When you provide enough common questions to fill the chat landing page, only your questions appear. When you provide fewer, Genie fills the remaining slots with auto-generated questions.

Expect to iterate on your Genie Agent based on testing and usage. For guidance on best practices for creating and iterating on an agent, see [Curate an effective Genie Agent](<../best_practices.md>).

### Add tags

You must have at least CAN EDIT permissions on a Genie Agent to add a tag. To add a governed tag, you must also have the ASSIGN permission on the governed tag. For more information on tags, see [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>).

1. Click **Configure** > **Settings**.
2. Click **General**.
3. Under **Tags**, add or update a tag:

   - If there are no tags, click the **Add tags** button.
   - If there are tags, click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
4. Select an existing tag **Key** and **Value** or enter a name of a new tag.

   - Tags that are governed are in the **Governed** section header and have a lock icon![Lock icon.](<../../_media/lockicon_bc1464_3ee2a7.svg>).
   - Tag keys are required. Whether a tag value is required depends on the tag key.
