---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/08_Additional_tips_when_working_in_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Additional tips when working in the canvas

[← Export and import a visual data prep file](<07_Export_and_import_a_visual_data_pr.md>) · [overview ↑](<_index.md>) · section 8/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following actions are available on the canvas to help you edit your visual data prep.

- **Rename an operator**: Click the box at the top of any configuration pane to rename the operator. Descriptive names make your visual data prep easier to understand at a glance. Some operators, such as the [SQL operator](<../built_in_operators/_index.md>), can reference the output of other operators by name.
- **Copy an operator**: Hover over an operator and click ![Copy icon.](<../../_media/copyicon_e5009c_55cec7.svg>), or select an operator and press **Cmd/Ctrl+C** then **Cmd/Ctrl+V**.
- **Delete an operator**: Hover over an operator and click ![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) in the toolbar that appears above it, or select the operator and press **Delete**.
- **Enable or disable an operator**: Right-click an operator, or a group, and select **Disable** to exclude it from runs, or **Enable** to include it again. A disabled operator produces no output rows, so downstream operators receive an empty result until you enable it.
- **Auto-layout**: Click ![DAG horizontal icon.](<../../_media/daghorizontalicon_25ef0a_5ee85d.svg>) in the header toolbar to automatically arrange all operators in a compact layout.
- **Fit view**: Click ![Zoom to fit icon.](<../../_media/zoomtofiticon_618118_d5e0ec.svg>) in the header toolbar to see all operators in the current viewport.
- **Undo and redo**: Press **Cmd/Ctrl+Z** and **Cmd/Ctrl+Shift+Z**, or use the undo and redo buttons in the header toolbar.
- **Open the command palette**: Press **Cmd+Shift+P** on macOS or **Ctrl+Shift+P** on Windows to quickly access editor actions.
- **View generated code**: Select **Table of contents** in the left panel, select an operator, then expand the **Generated code** section to see the code Designer generates for it. For more, see [The table of contents](<../what_is_lakeflow_designer.md#table-of-contents>).
- **View version history**: Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) in the right pane to open the visual data prep's version history, which lists its changes. Select a version to see a visual diff on the canvas that compares it with the following version, with added, removed, and changed operators highlighted. Hovering over an operator in the table of contents highlights the matching operator in both versions of the diff.

## Additional resources

- [Ingest data into Lakeflow Designer](<../ingest_data.md>)
- [Built-in operators in Lakeflow Designer](<../built_in_operators/_index.md>)
