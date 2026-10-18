---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/09_Use_keyboard_shortcuts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Use keyboard shortcuts

[← Python error highlighting](<08_Python_error_highlighting.md>) · [overview ↑](<_index.md>) · section 9/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To display keyboard shortcuts, select **Help > Keyboard shortcuts**. The keyboard shortcuts available depend on whether the cursor is in a code cell (edit mode) or not (command mode).

The tables below show available keyboard shortcuts.

### Edit mode shortcuts

| Function | MacOS shortcut | Windows shortcut |
| --- | --- | --- |
| Switch to Command Mode | `Esc` | `Esc` |
| Run command and insert new cell below | `Option` + `Enter` | `Alt` + `Enter` |
| Insert a cell above | `Ctrl` + `Option` + `P` | `Ctrl` + `Alt` + `P` |
| Insert a cell below | `Ctrl` + `Option` + `N` | `Ctrl` + `Alt` + `N` |
| Move to previous/next cell | `Option` + `Up`/`Down` | `Alt` + `Up`/`Down` |
| Split a cell at cursor | `Ctrl` + `Option` + `-` | `Ctrl` + `Alt` + `-` |
| Delete current line | `⌘` + `Shift` + `K` | `Ctrl` + `Shift` + `K` |
| Delete current cell | `Ctrl` + `Option` + `D` | `Ctrl` + `Alt` + `D` |
| Move up or to previous cell | `Up` | `Up` |
| Move down or to next cell | `Down` | `Down` |
| Autocomplete | `Ctrl` + `Space` | `Ctrl` + `Space` |
| Automatic Genie Code Autocomplete | `Ctrl` + `Shift` + `Space` | `Ctrl` + `Shift` + `Space` |
| Inline Genie Code | `⌘` + `I` | `Ctrl` + `I` |
| Parameter hints | `⌘` + `Shift` + `Space` | `Ctrl` + `Shift` + `Space` |
| Docstring | `⌘` + (`K`, `I`) | `Ctrl` + (`K`, `I`) |
| Multiple cursors | `Option` + `Click` | `Alt` + `Click` |
| Column (box) select | `Option` + `Shift` + `Drag` | `Alt` + `Shift` + `Drag` |
| Indent/Unindent selection | `⌘` + `]`/`[` | `Ctrl` + `]`/`[` |
| Undo typing | `⌘` + `Z` | `Ctrl` + `Z` |
| Redo typing | `⌘` + `Shift` + `Z` | `Ctrl` + `Shift` + `Z` |
| Toggle line comment | `⌘` + `/` | `Ctrl` + `/` |
| Add line comment | `⌘` + (`K`, `C`) | `Ctrl` + (`K`, `C`) |
| Remove line comment | `⌘` + (`K`, `U`) | `Ctrl` + (`K`, `U`) |
| Multi-cursor edit | `⌘` + `Option` + `Up`/`Down` | `Ctrl` + `Option` + `Up`/`Down` |
| Increase font size | `Option` + `+` | `Alt` + `+` |
| Decrease font size | `Option` + `-` | `Alt` + `-` |

### Command mode shortcuts

| Function | Mac OS shortcut | Windows shortcut |
| --- | --- | --- |
| Switch to Edit Mode | `Enter` | `Enter` |
| Cancel execution for selected cells | `I`, `I` | `I`, `I` |
| Cancel execution (skip prompt) | `Shift` + (`I`, `I`) | `Shift` + (`I`, `I`) |
| Delete current cell | `D`, `D` | `D`, `D` |
| Delete current cell (skip prompt) | `Shift` + (`D`, `D`) | `Shift` + (`D`, `D`) |
| Go to first cell | `G`, `G` | `G`, `G` |
| Go to last cell | `Shift` + `G` | `Shift` + `G` |
| Undo cut/delete cells | `⌘` + `Z`/`Z` | `Ctrl` + `Z`/`Z` |
| Copy current cell | `⌘` + `C` | `Ctrl` + `C` |
| Cut current cell | `⌘` + `X` | `Ctrl` + `X` |
| Paste cell | `⌘` + `V` | `Ctrl` + `V` |
| Insert a cell above | `A` | `A` |
| Insert a cell below | `B` | `B` |
| Toggle cell output | `O` | `O` |
| Toggle cell title | `T` | `T` |
| Scroll down | `Space` | `Space` |
| Scroll up | `Shift` + `Space` | `Shift` + `Space` |
| Toggle keyboard shortcuts menu | `H` | `H` |
| Merge with cell below | `Shift` + `M` | `Shift` + `M` |
| Move to previous cell | `Up`/`P`/`K` | `Up`/`P`/`K` |
| Move to next cell | `Down`/`N`/`J` | `Down`/`N`/`J` |
| Add adjacent cell to selection | `Shift` + `Up`/`Down` | `Shift` + `Up`/`Down` |
| Select all cells | `⌘` + `A` | `Ctrl` + `A` |
| Select multiple cells | `⌘` + `Click` | `Ctrl` + `Click` |
| Toggle line numbers | `L` | `L` |
| Expand/Collapse cell headings | `Right`/`Left` | `Right`/`Left` |

### Shared shortcuts

| Function | MacOS shortcut | Windows shortcut |
| --- | --- | --- |
| Toggle command palette | `⌘` + `Shift` + `P` | `Ctrl` + `Shift` + `P` |
| Find | `⌘` + `F` | `Ctrl` + `F` |
| Replace | `Ctrl` + `Option` + `F` | `Ctrl` + `Alt` + `F` |
| Format code | `⌘` + `Shift` + `F` | `Ctrl` + `Shift` + `F` |
| Run command and move to next cell | `Shift` + `Enter` | `Shift` + `Enter` |
| Run selected command(s) | `⌘` + `Enter` | `Ctrl` + `Enter` |
| Debug cell | `Option` + `Shift` + `D` | `Alt` + `Shift` + `D` |
| Debugger: Continue | `F7` | `F7` |
| Debugger: Next Line | `F8` | `F8` |
| Debugger: Step Into | `F9` | `F9` |
| Debugger: Step Out | `Shift` + `F9` | `Shift` + `F9` |
| Run all commands | `Option` + `Shift` + `Enter` | `Alt` + `Shift` + `Enter` |
| Run all above commands (exclusive) | `Option` + `Shift` + `Up` | `Alt` + `Shift` + `Up` |
| Run all below commands (inclusive) | `Option` + `Shift` + `Down` | `Alt` + `Shift` + `Down` |
| Clear state and outputs | `0`, `0` | `0`, `0` |
| Run selected text or active statement | `Ctrl` + `Shift` + `Enter` | `Ctrl` + `Shift` + `Enter` |
| Run active SQL statement | `⌘` + `Shift` + `Enter` | `Ctrl` + `Shift` + `Enter` |
| Move a cell up | `Ctrl` + `Option` + `Up` | `Ctrl` + `Alt` + `Up` |
| Move a cell down | `Ctrl` + `Option` + `Down` | `Ctrl` + `Alt` + `Down` |
| Toggle comments panel / add comment | `Ctrl` + `Option` + `M` | `Ctrl` + `Alt` + `M` |
| Toggle workspace panel | `Ctrl` + `Option` + `E` | `Ctrl` + `Alt` + `E` |
| Toggle catalog panel | `Ctrl` + `Option` + `C` | `Ctrl` + `Alt` + `C` |
| Toggle Genie Code panel | `Ctrl` + `Option` + `A` | `Ctrl` + `Alt` + `A` |
| Toggle focus mode | `Ctrl` + `Option` + `O` | `Ctrl` + `Alt` + `O` |
| Close current tab | `Ctrl` + `Option` + `W` | `Ctrl` + `Alt` + `W` |
| Create new tab | `Ctrl` + `Option` + `T` | `Ctrl` + `Alt` + `T` |
| Switch to left tab | `Ctrl` + `Option` + `Left` | `Ctrl` + `Alt` + `Left` |
| Switch to right tab | `Ctrl` + `Option` + `Right` | `Ctrl` + `Alt` + `Right` |
| Close all tabs | `Ctrl` + `Option` + `Shift` + `A` | `Ctrl` + `Alt` + `Shift` + `A` |
