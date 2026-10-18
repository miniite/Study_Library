---
id: "TOOLS/Databricks/MS_Learn/11_Genie/file_upload"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/file-upload"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upload a file to a Genie Agent

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/file-upload)

<!-- explainer:start -->
> **From Microsoft Learn** - Upload CSV, Excel, and PDF files directly into a Genie Agent to analyze them alongside Unity Catalog tables in natural-language conversations. CSV and Excel are in Public Preview; PDF is in Beta.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/file-upload](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/file-upload); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Uploading CSV and Excel files is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Uploading PDF files is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Upload CSV, Excel, and PDF files directly into a Genie Agent so users can query them in natural language alongside Unity Catalog tables. This is useful for quick data validation, lightweight analysis, and working with external datasets without manual import or transformation.

Note

Genie Agents were formerly known as Genie Spaces.

## Overview

Uploading files to a Genie Agent allows you to explore data in a Genie Agent conversation. You can add files to agents that also include Unity Catalog tables, making it possible to analyze uploaded data alongside existing sources. Instead of manually importing and transforming datasets, you can drag and drop a file into the chat and begin querying it immediately. This is useful for quick data validation, lightweight analysis, and working with external datasets without additional setup.

To let an agent answer questions across unstructured files stored in Unity Catalog volumes instead of uploading a file to a single conversation, see [Analyze files in volumes with a Genie Agent](<volumes/_index.md>).

## Requirements

- Genie Agents must be enabled in your workspace. See [Create and manage a Genie Agent](<set_up/_index.md>).
- The **Upload data using the UI** workspace admin setting must be enabled. See [Disable the upload data UI](<../25_Administration/disable_upload_data_ui.md>).
- A workspace admin must enable the preview from the [Previews page](<../25_Administration/manage_previews.md>). Use the **Genie - Upload File** toggle to manage access.
- To upload PDF files (Beta), a workspace admin must enable the **Upload Local PDFs to Genie Agents** toggle from the [Previews page](<../25_Administration/manage_previews.md>). The following additional requirements apply:
  - Partner-Powered AI features must be enabled. See [Partner-powered AI features](<partner_powered.md>).
  - PDF uploads are not supported in compliance security profile workspaces.
- At least CAN VIEW permissions on the Genie Agent. See [Genie Agent ACLs](<../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#genie-agent-acls>).

## File requirements

You can upload up to 25 files per conversation, regardless of file type.

### CSV and Excel files

The following requirements apply to CSV and Excel file uploads:

- Each file must be smaller than 200 MB.
- Each file must contain fewer than 100 columns.
- Excel files can contain multiple sheets. Genie displays sample data from the first sheet by default, but all sheets that can be parsed are available. To query a specific sheet, reference it by name when asking Genie.

### PDF files

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Upload Local PDFs to Genie Agents** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

PDF uploads require Agent mode, a multi-step reasoning mode for complex, exploratory questions. See [Agent mode](<concepts/06_Agent_mode.md#agent-mode>).

- Each PDF must be smaller than 20 MB.
- Each PDF must contain no more than 100 pages.
- Each PDF is limited to 15,000 characters.
- Uploaded PDFs apply only to the current conversation. New chat threads do not include context from previously uploaded PDFs.
- PDF uploads are only available through the UI. API-based file uploads are not supported.

## Upload a file

Only the user who uploaded the file can access it.

Upload files in one of the following ways:

- Drag and drop the file into the chat window.
- Click ![Paperclip icon.](<../_media/paperclipicon_437bbb_853f19.svg>) to select a file from your file browser.

![A Genie Agent shows the paperclip icon.](<../_media/upload_file_694165_e224ad.png>)

Uploading a file no longer sends a message automatically. You can add a prompt to send with the file, or upload the file and then ask questions about it. After the file is uploaded and processed, Genie displays the data in the response. You can ask questions about the uploaded file and any other data in the Genie Agent.

Note

Uploaded files are stored in a user- and agent-specific Unity Catalog managed volume. The volume is not listable and does not appear in the schema browser. Permissions on uploaded files do not need to be managed manually. Users are automatically granted USE CATALOG, USE SCHEMA, READ VOLUME, and WRITE VOLUME privileges on their uploaded files.

Azure Databricks stores uploaded files in customer-managed root storage on classic workspaces and in [default storage](<../25_Administration/default_storage.md>) on serverless workspaces.

For more information about managed volumes, see [What are Unity Catalog volumes?](<../06_Data_guides/volumes/_index.md>).

## View available files

To view files that have been uploaded to the agent, click ![Paperclip icon.](<../_media/paperclipicon_437bbb_853f19.svg>) to open the file menu. If an uploaded Excel file has multiple sheets, they appear as separate files in the menu.

## Adjust file format settings

To adjust the formatting settings applied to a file:

1. Click ![Paperclip icon.](<../_media/paperclipicon_437bbb_853f19.svg>) to open the file menu.
2. Click ![Wrench icon.](<../_media/wrenchicon_11c859_b06f6e.svg>) the wrench icon to the right of the file.
3. Adjust settings in the **File Format Settings** dialog.
4. Click **Apply changes** to preview your changes.
5. Click **Save** to keep your changes and close the dialog.

## Remove a file

Files uploaded to a Genie Agent have no fixed retention period. They remain available until one of the following happens:

- The user removes the file by clicking ![Trash icon.](<../_media/trashicon_c528d4_c7b671.svg>) the trash icon next to the file in the attached files menu.
- The conversation is deleted.
- The Genie Agent is deleted. Files are automatically removed from managed storage when the agent is deleted.

![An expanded file list showing a trash icon to the right of a file name.](<../_media/delete_file_c85b33_0962e1.png>)

## Disable file uploads

A workspace admin can prevent the ability to upload files to a Genie Agent. To do so, turn off **Upload data using the UI**. See [Disable the upload data UI](<../25_Administration/disable_upload_data_ui.md>).

## FAQ

### Who can access uploaded files?

Only the user who uploaded the file can access it.

### What data is sent to the LLM?

A subset of the data from uploaded files is sent to the external model and used to improve the response quality and properly parse the files.

### Why can't I upload a file?

The **Upload data using the UI** workspace setting might be turned off, or the **Genie - Upload File** preview might be disabled for your workspace. See [Disable the upload data UI](<../25_Administration/disable_upload_data_ui.md>).
