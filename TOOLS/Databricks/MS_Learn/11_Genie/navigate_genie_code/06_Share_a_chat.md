---
id: "TOOLS/Databricks/MS_Learn/11_Genie/navigate_genie_code/06_Share_a_chat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate Genie Code - Share a chat

[← Genie Code customizations](<05_Genie_Code_customizations.md>) · [overview ↑](<_index.md>) · section 6/6 of [Navigate Genie Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Navigate the Genie Code interface in Azure Databricks: the chat pane, full page command center, settings, customizations, chat tabs, sharing, and attachments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code](https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share Genie Code chats with other users, groups, or service principals.

To share a chat:

1. From full page Genie Code, the chat pane, or chat history, hover over the chat you want to share and click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu.
2. Click ![Share icon.](<../../_media/shareicon_cf8f5d_a4941d.svg>) **Share**.
3. In the share dialog, add the users, groups, or service principals to share with. Recipients receive **Can View** permission on the chat. See [Genie Code chat ACLs](<../../26_Security_compliance/access_control/_index.md>).
4. (Optional) Check **Email new users** to send an email notification to newly added users.
5. (Optional) To share a direct link to the chat, click ![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) **Copy link** at the bottom of the share dialog.
6. Click **Add** to share the conversation.

## Branch and edit chats

Genie Code can branch a chat into a separate thread or edit it in place so you can revise a chat or explore a different direction. You can fork a chat from a point you choose, ask a side question with `/btw`, or edit an earlier message to regenerate the chat. See [Branch and edit Genie Code chats](<../branch.md>).

## Attach files

To attach files as context for the current chat, click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the prompt box or drag and drop files into the prompt box.

Genie Code supports the following file types: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.pdf`, `.csv`, `.xlsx`, `.xls`, `.json`, and `.jsonl`.

By default, Genie Code uses attached files only in the current chat and does not save them to the workspace file system. To keep a file, ask Genie Code to save it to your workspace.

## Select a level of effort

The selector in the prompt box shows the current level of effort and lets you change it for a conversation:

- **Auto** (default, recommended): This level provides the highest quality for any task.
- **Low**: This level lowers the cost for simpler tasks.

Genie Code saves your selection for the conversation. If no levels are available, the selector does not appear.

## Give feedback on Genie Code answers

Let Databricks know whether Genie Code answers are useful:

1. Hover just below the Genie Code answer.
2. Click the Useful ![Thumb up icon.](<../../_media/assistant_thumb_up_298042_0d7d73.svg>) or Not useful ![Thumb down icon.](<../../_media/assistant_thumb_down_e7dee4_066a95.svg>) button.

## Additional resources

- [Genie Code features and capabilities](<../features_capabilities.md>)
- [Genie Code](<../genie_code.md>)
- [Genie Code scheduled tasks](<../scheduled_tasks.md>)
- [Tips to improve Genie Code responses](<../tips.md>)
