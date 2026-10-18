---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/03_Step_1_Configure_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Step 1: Configure your agent

[← Requirements](<02_Requirements.md>) · [Step 2: Test your agent →](<04_Step_2_Test_your_agent.md>) · section 3/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure your agent and provide knowledge sources for it to use to answer questions.

1. In the **Name** field, enter a name for your agent.
2. In the **Description** field, describe what your agent can do.
3. In the **Knowledge source** panel, add your knowledge source. You can choose to provide files in a volume, files in a table, or an AI Search index.

   ### Files in a Volume

   For files in a Unity Catalog volume or directory, the following file types are supported: txt, pdf, md, ppt/pptx, and doc/docx. Files larger than 100 MB are automatically skipped during ingestion and are not included in the knowledge base. PDF, DOC, DOCX, PPT, and PPTX files with more than 500 pages are also skipped. For PowerPoint files, each slide counts as a page. TXT and MD files have no page limit.

   1. Under **Type**, select **Files in a Volume**.
   2. In the **Source** field, select the Unity Catalog volume or volume directory that contains your files.
   3. In the **Name** field, enter a name for your knowledge source.
   4. Under **Describe the content**, describe what content the knowledge source contains to help the agent understand when to use this data source.

   ### Files in a Table

   You can use files in a Unity Catalog table as a knowledge source. Tables ingested from [SharePoint](https://learn.microsoft.com/en-us/azure/databricks/ingestion/sharepoint) or [Google Drive](https://learn.microsoft.com/en-us/azure/databricks/ingestion/google-drive) using Databricks connectors produce the expected format automatically. For tables ingested from other sources such as [Jira](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/jira-pipeline) or [Confluence](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/confluence-pipeline), you may need to transform the data to match the required schema.

   Note

   The Unity Catalog table must meet the following requirements:

   - The table is either a [streaming table](<../../07_Data_Engineering/streaming_tables.md>) or a table with [Change data feed](<../../21_Tables/change_data_feed/_index.md>) enabled.
   - The table contains a content column of `BINARY` or `STRING` type.
   - The table contains a `metadata` or `_metadata` column of `STRUCT` type with the following fields:
     - `file_path`: string
     - `file_name`: string, including the file extension
     - `file_size`: long
     - `file_modification_time`: timestamp

   1. Under **Type**, select **Files in a Table**.
   2. In the **Source** field, select the Unity Catalog table that contains your data.
   3. (Optional) In the **File content column** field, select the column that contains the file content. This defaults to the `content` column if not specified. Only `BINARY` and `STRING` type columns are shown.
   4. In the **Name** field, enter a name for your knowledge source.
   5. Under **Describe the content**, describe what content the knowledge source contains to help the agent understand when to use this data source.

   ### AI Search Index

   Note

   AI Search indexes are only supported if the index uses one of the following embedding models: `databricks-gte-large-en`, `databricks-bge-large-en`, or `databricks-qwen3-embedding-0-6b`. When creating your index, ensure you select one of these embedding models. For more information, see [Create an AI Search index](<../create_ai_search/_index.md>).

   1. Under **Type**, select **AI Search Index**.
   2. In the **Source** field, select the index you want to provide the agent.
   3. In the **Name** field, enter a name for your knowledge source.
   4. In the **Doc URI Column**, select the column with a link or reference to where the information came from. The agent uses this in its citations.
   5. In the **Text Column** field, specify the column that contains the raw text you want the agent to retrieve.
   6. Under **Describe the content**, describe what content the knowledge source contains to help the agent understand when to use this data source.
4. (Optional) If you would like to add more knowledge sources, click **Add knowledge source**. You can provide up to 10 knowledge sources.
5. (Optional) In the **Instructions** field, specify guidelines for how the agent should respond.
6. Click **Create Agent**.

It can take up to a few hours to create your agent and sync the knowledge sources you provided. When the agent is ready, the right side panel displays the synced knowledge sources.

Important

If you update or add files to your knowledge sources, you must click **![Sync icon.](<../../_media/syncicon_99878b_3ae419.svg>) Sync** for the agent to pick up the changes. Syncing is done incrementally. For example, if you add a new file to a previously synced Unity Catalog volume, syncing only processes the newly added file.

Any user with `CAN MANAGE` permission on the knowledge assistant can sync knowledge sources.
