---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/06_Manage_knowledge_sources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Manage knowledge sources

[← Step 3: Improve quality](<05_Step_3_Improve_quality.md>) · [Manage permissions →](<07_Manage_permissions.md>) · section 6/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create a knowledge assistant, you can add, remove, and update knowledge sources without recreating the agent. Only the creator of the knowledge assistant can add or remove knowledge sources. Any user with `CAN MANAGE` permission can update the knowledge source name and description, and sync knowledge sources.

You can draft multiple changes at once — for example, add a new source, remove an existing one, and update the description of another — and then apply all changes simultaneously when you click **Save and Update**.

### Add a knowledge source

1. On the agent configuration page, go to the **Sources** tab.
2. Click **+ Add** below the existing knowledge source cards.
3. Select the type of knowledge source to add (files in a Unity Catalog volume, files in a Unity Catalog table, or AI Search index) and configure it as described in [Step 1: Configure your agent](#step-1-configure-your-agent).
4. Click **Save and Update**.

The agent begins syncing the new knowledge source. Existing knowledge sources and their data are not affected.

Note

You can provide up to 10 knowledge sources per knowledge assistant. Adding a file source starts an ingestion job that can take time depending on the volume of data.

### Remove a knowledge source

1. On the agent configuration page, go to the **Sources** tab.
2. Hover over the knowledge source card you want to remove and click the trash icon ![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) in the top right corner.
3. In the confirmation dialog, click **Confirm** to remove the source.
4. Click **Save and Update**.

The knowledge source and its associated data are removed from the agent. This action is not easily reversible because re-adding the source requires re-ingesting the data.

Important

You cannot remove the last remaining knowledge source. A knowledge assistant must always have at least one knowledge source.

### Update knowledge source details

You can update the name and description of an existing knowledge source. These details help the agent understand when to use each source.

1. On the agent configuration page, go to the **Sources** tab.
2. Hover over the knowledge source card you want to edit and click the pencil icon.
3. Update the **Name** or **Description** fields.
4. Click **Save and Update**.
