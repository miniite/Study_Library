---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/08_Use_PDFs_in_Information_Extraction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - Use PDFs in Information Extraction

[← Manage permissions](<07_Manage_permissions.md>) · [overview ↑](<_index.md>) · section 8/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PDFs are not yet supported natively in Information Extraction and Custom LLM. However, you can use UI workflow to convert a folder of PDF files into markdown, then use the resulting Unity Catalog table as input when building your agent. This workflow uses [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) for the conversion. Follow these steps:

1. Click **Agents** in the left navigation pane.
2. In the Information Extraction or Custom LLM use cases, click **Use PDFs**.
3. In the side panel that opens, enter the following fields to create a new workflow to convert your PDFs:

   1. **Select folder with PDFs or images**: Select the Unity Catalog folder containing the PDFs you want to use.
   2. **Select destination table**: Select the destination schema for the converted markdown table and, optionally, adjust the table name in the field below.
   3. **Select active SQL warehouse**: Select the SQL warehouse to run the workflow.

   ![Configure the workflow to use PDFs.](<../../_media/pdfs_config_edb7f9_593331.png>)
4. Click **Start import**.
5. You will be redirected to the **All workflows** tab, which lists all of your PDF workflows. Use this tab to monitor the status of your jobs.

   ![Review the workflow status to use PDFs.](<../../_media/pdfs_status_f02090_cdcbfb.png>)

   If your workflow fails, click on the job name to open it and view error messages to help you debug.
6. When your workflow has completed successfully, click on the job name to open the table in Catalog Explorer to explore and understand the columns.
7. Use the Unity Catalog table as input data when configuring your agent.

## Limitations

- Information Extraction agents have a 128k token max context length.
- Workspaces that have [Enhanced Security and Compliance](<../../26_Security_compliance/privacy.md#esc>) enabled are not supported.
- Union schema types are not supported.
