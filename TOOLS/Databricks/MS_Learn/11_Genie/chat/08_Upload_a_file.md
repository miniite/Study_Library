---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/08_Upload_a_file"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Upload a file

[← Add to Genie One's memory](<07_Add_to_Genie_One_s_memory.md>) · [overview ↑](<_index.md>) · section 8/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Genie One File Upload** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Upload CSV, Excel, PDF, image, Word, PowerPoint, and plaintext files directly into a chat conversation to analyze them in natural language alongside your other data. Uploaded files are private to the conversation you add them to, and only you can access them.

To upload a file, select ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the message composer, then **![Paperclip icon.](<../../_media/paperclipicon_437bbb_853f19.svg>) Add files**. You can also drag and drop files onto the composer or paste them from your clipboard. To see the files in a conversation, select ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and open the **Uploaded files** list.

![Genie One composer with the add menu open, showing the Add files option](<../../_media/upload_file_8b25be_65940f.png>)

File requirements:

- Each CSV or Excel file must be smaller than 200 MB. An Excel file can contain multiple sheets. To query a specific sheet, reference it by name.
- Each PDF must be smaller than 20 MB and contain no more than 100 pages. Genie One reads up to 4,000 characters per page.
- Each image (PNG, JPG, or JPEG) must be smaller than 5 MB. Genie One automatically downscales larger images.
- You can upload Word (`.docx`) and PowerPoint (`.pptx`) files.
- You can upload plaintext files, including text (`.txt`) and Markdown (`.md`) files.
- You can upload up to 100 files per conversation, and up to 5 files in a single action.

Databricks stores uploaded files in a Unity Catalog managed volume, in customer-managed root storage on classic workspaces or in [default storage](<../../25_Administration/default_storage.md>) on serverless workspaces. For details, see  [Upload a file](<../file_upload.md#upload>).

Uploaded files have no fixed retention period and no configurable lifecycle policy. They remain until you remove them or delete the conversation. For details, see  [Remove a file](<../file_upload.md#remove>).

## Code execution

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Genie One can run code in a secure, isolated sandbox to take on work that goes beyond SQL, such as advanced analyses and creating spreadsheets and presentations. Code runs on your behalf using only the permissions you already have. See [Code execution in Genie One](<../code_execution.md>).

## Documents

Ask Genie One to draft a shareable document from any chat conversation. The document opens in a canvas pane alongside the chat, where you can edit and share it. See [Documents in Genie One](<../documents.md>).

## Connect to external tools and sources

Connect external data sources such as Google Drive, SharePoint, GitHub, Glean, and Atlassian to a chat conversation in Genie One. See [Connect Genie One to external tools and sources](<../external_sources.md>).

## Share a chat

You can share a chat conversation with all users in your account as read-only.

1. Click **Share** in the upper-right corner of the conversation.
2. Select **Anyone in this account**.
3. Click **![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) Copy link** and share the link with others.

   ![Share a chat conversation](<../../_media/share_chat_5547b4_10b5c7.png>)

To make a conversation private again, click **Share** and select **Only me**.

## Limitations

- File upload is not currently supported for users who have only [consumer access](<../consumers.md>), or in the [Genie mobile app](<../mobile.md>).
- Workspaces with many Genie Agents might experience reduced routing accuracy.

## Additional resources

- [Use Genie One](<../genie_one/_index.md>)
- [Create a connection](<../../06_Data_guides/database_federation/_index.md>)
