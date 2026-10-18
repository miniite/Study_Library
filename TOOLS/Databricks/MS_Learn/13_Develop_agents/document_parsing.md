---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/document_parsing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/document-parsing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Document Parsing

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/document-parsing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to parse and visualize document structure using Document Parsing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/document-parsing](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/document-parsing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Document Parsing uses state-of-the-art research techniques to extract and visualize structured data from a wide range of document types, including but not limited to PDFs, images, Word documents (DOC/DOCX), and PowerPoint files (PPT/PPTX). It's designed to handle complex layouts such as tables, charts, and mixed text-image content.

Document parsing is available through the [Agent Bricks UI](#ui), in [SQL](#sql), and with the [REST API](#rest-api).

## Create a document parsing agent in the UI

### Requirements

- A workspace that includes the following:
  - Serverless compute enabled. See [Serverless compute requirements](<../18_Compute/serverless.md#requirements>).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>).
  - Access to a [serverless usage policy](<../25_Administration/budget_policies.md>) with a nonzero budget.
- This function is only available in some regions, see [AI function availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-functions-azure).
  - The `ai_parse_document` function is also available to workspaces with the [Enhanced Security and Compliance add-on](<../26_Security_compliance/enhanced_security_compliance/_index.md>).

Use Document Parsing to parse your documents and visualize their structure.

1. Go to ![Agents icon.](<../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace.
2. Click **Create Agent** > **Document Parsing**.
3. Select your source document. You can choose to upload a file or select one from an existing Unity Catalog catalog. Supported formats include: PDF, images, DOC/DOCX, and PPT/PPTX.
4. Click **Parse document**.

Parsing your document can take a few minutes. When complete, Document Parsing shows the source document on the left and the parsed document on the right. You can choose to view the parsed document as **Formatted** text or **Raw JSON**.



## Process and query results

To view the `ai_parse_document` query and run it on more documents, click **Use Agent** and choose either to run the query from the SQL Editor or Notebook. You can edit the query to point to the volume or table your documents live in.

To prepare the parsed output for retrieval (RAG), use [`ai_prep_search`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_prep_search) (Beta) downstream.

## Parse documents in SQL

Call [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) in SQL to parse documents at scale:

```sql
SELECT
  ai_parse_document(
    content,
    map('version', '2.0')
  ) AS parsed
FROM READ_FILES('/Volumes/my_catalog/my_schema/my_documents', format => 'binaryFile');
```

See the [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) SQL reference.

## Parse documents with the REST API

Use the REST API to parse documents from applications, services, and automation workflows. See the [REST API docs](https://docs.databricks.com/api/ai-functions/v1/ai-parse-document) for reference.

`ai_parse_document` REST API requests are limited to 100 pages per document.

The default rate limit for `ai_parse_document` REST API requests is 250 requests per minute per workspace. Contact your Databricks account team to request a higher limit.

`ai_parse_document` reads its input from a Unity Catalog volume. The following example uploads a local PDF to a volume with the [Files API](https://learn.microsoft.com/api/workspace/files/upload), then parses it.

First, upload the document to a volume:

```bash
curl -X PUT "$DATABRICKS_HOST/api/2.0/fs/files/Volumes/my_catalog/my_schema/my_volume/invoice.pdf?overwrite=true" \
     -H "Authorization: Bearer $DATABRICKS_TOKEN" \
     -H "Content-Type: application/octet-stream" \
     --data-binary @invoice.pdf
```

Then parse the uploaded document by passing its volume path as `content`:

```bash
curl -X POST "$DATABRICKS_HOST/api/2.0/ai-functions/ai-parse-document" \
     -H "Authorization: Bearer $DATABRICKS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
  "content": "/Volumes/my_catalog/my_schema/my_volume/invoice.pdf"
}'
```

## Limitations

See [`ai_parse_document` limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document#limitations).
