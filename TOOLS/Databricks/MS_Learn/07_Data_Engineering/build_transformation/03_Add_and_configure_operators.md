---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/03_Add_and_configure_operators"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Add and configure operators

[← Add a data source](<02_Add_a_data_source.md>) · [Use Genie Code →](<04_Use_Genie_Code.md>) · section 3/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add an operator, open the operator menu in the side pane on the left side of the canvas. Click an operator to add it to the canvas, or drag an operator from the menu onto the canvas. You can also click the **+** button next to any existing operator to add a new operator with an automatic connection.



To configure an operator, double-click it, or hover over it and click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) (**Edit operator**), to open the configuration pane. Set the options for that operator type, then click **Apply**.

For details on each available operator, see [Built-in operators in Lakeflow Designer](<../built_in_operators/_index.md>). For details on creating your own user-defined operators, see [User-defined operators in Lakeflow Designer](<../user_operators/_index.md>).

## Connect operators

To connect two operators, click and drag from the output handle (the small circle on the right edge of an operator) to the input handle (the small circle on the left edge of the next operator). This specifies that data flows from the first operator into the second. Data flows from left to right through the visual data prep.

![LFD canvas showing a connection between two operators.](<../../_media/operator_ports_redesign_01fad7_015527.gif>)

Some operators, such as **Join** and **Combine**, accept multiple inputs.

To remove a connection, hover over it and click ![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) in the toolbar that appears over the connection.
