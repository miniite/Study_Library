---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/04_Use_Genie_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Use Genie Code

[← Add and configure operators](<03_Add_and_configure_operators.md>) · [Preview results →](<05_Preview_results.md>) · section 4/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

At any time while editing in Lakeflow Designer, you can create prompts to Genie Code to help. See [Genie Code](<../../11_Genie/genie_code.md>).

![LFD Genie Code prompt](<../../_media/re_genie_code_ff6a8c_e41d3a.png>)

When using Genie Code, the following buttons provide additional functionality:

- ![Paperclip icon.](<../../_media/paperclipicon_437bbb_853f19.svg>): Attaches a file to use as part of the prompt.
- ![At icon.](<../../_media/aticon_1fd022_cfc5cd.svg>): Use to mention objects, such as tables or files, to use as part of the prompt.
- ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>): Starts a new chat thread with new agent context.
- ![Reader mode icon.](<../../_media/readermodeicon_c0b12b_c8f865.svg>): Opens the side pane for conversation history, and a more detailed view of what the agent is doing.

Genie Code shows a one-line summary of its most recent edit above the input box.
