---
id: "TOOLS/Databricks/MS_Learn/11_Genie/navigate_genie_code/02_Full_page_Genie_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate Genie Code - Full page Genie Code

[← Genie Code chat pane](<01_Genie_Code_chat_pane.md>) · [Genie Code settings →](<03_Genie_Code_settings.md>) · section 2/6 of [Navigate Genie Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Navigate the Genie Code interface in Azure Databricks: the chat pane, full page command center, settings, customizations, chat tabs, sharing, and attachments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code](https://learn.microsoft.com/en-us/azure/databricks/genie-code/navigate-genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code has a full page command center experience where the active chat is shown prominently, surfacing assets like notebooks and files alongside it as tabs when needed. You can start work directly from Genie Code, run multiple chats in parallel, switch between chats while they continue running in the background, and personalize how Genie Code works with skills, instructions, and MCP servers.

Full page Genie Code is the recommended experience for starting work from scratch or running multiple tasks in parallel. If you are primarily working with an existing asset, such as debugging a notebook, monitoring an endpoint, or exploring a table in Unity Catalog, the [chat pane](<_index.md>) is a convenient alternative.

### Open full page Genie Code

You can open full page Genie Code in either of the following ways:

- On your workspace home page, select **![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Code** in the prompt box, enter a prompt, and submit it. Full page Genie Code opens and starts working on your prompt.

  ![The workspace home page prompt box with Code selected.](<../../_media/genie_code_home_page_entrypoint_0bf2a6_a2360c.png>)
- In the Genie Code chat pane, click **![Arrows expand icon.](<../../_media/arrowsexpandicon_b1dd68_07b285.svg>) Maximize**.

  ![The Maximize button in the Genie Code side pane.](<../../_media/genie_code_full_page_entrypoint_5c613d_7caf7d.png>)

Start a new chat and describe what you want Genie Code to do. Genie Code works on the task directly in the chat, running analysis and making changes as it goes. When it needs to edit or run a specific asset such as a notebook or file, that asset opens as a tab alongside the chat so you can review it. For some assets, such as AI/BI dashboards, Genie Code might navigate to that page to make edits and keep the chat in the side pane.

### Overview of full page Genie Code

![Full page Genie Code interface showing the chat sidebar with the scheduled tasks and chat lists.](<../../_media/genie_code_full_page_tour_6e8091_8c8c8e.png>)

- **![Sidebar icon.](<../../_media/sidebaricon_4eca48_0d445f.svg>) Close chat bar**: Collapse the full page Genie Code chat sidebar.
- **![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) More options**: Access Genie Code settings, get help, and send feedback to Databricks.
- **![New chat icon.](<../../_media/newchaticon_e4cb07_ba5a3f.svg>) New chat**: Start a new Genie Code chat.
- **![Books icon.](<../../_media/booksicon_67109a_e77bf6.svg>) Customization**: Manage [skills](<../skills/_index.md>), [instructions](<../instructions.md>), and [MCP servers](<../mcp/_index.md>) to personalize how Genie Code works.
- **![Calendar clock icon.](<../../_media/calendarclockicon_2c67dc_428f59.svg>) Schedules**: Manage scheduled tasks.
- **![Search icon.](<../../_media/searchicon_6d3c17_914709.svg>) Search**: Search your Genie Code chats to quickly find previous chats and continue work.
- **Scheduled tasks list**: Most recent run of each scheduled task is shown here.
- **Chat list**: Shows all your Genie Code chats. Each entry shows the chat title and when the last prompt was sent.
  - To switch chats, click any entry. You can switch while Genie Code is still working, whether it is running in the chat or editing a notebook.
  - To manage a chat, hover over it and click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu. You can share, make a copy, rename, or delete the chat.
- **Chat view**: The active chat, where Genie Code performs work. Assets Genie Code produces open as tabs alongside the chat, or redirect to the asset page.
