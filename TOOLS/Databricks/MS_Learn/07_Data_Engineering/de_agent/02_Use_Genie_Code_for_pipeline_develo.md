---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/de_agent/02_Use_Genie_Code_for_pipeline_develo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie Code for pipeline development - Use Genie Code for pipeline development

[← What is Genie Code for pipeline development?](<01_What_is_Genie_Code_for_pipeline_de.md>) · [Capabilities →](<03_Capabilities.md>) · section 2/4 of [Use Genie Code for pipeline development](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Genie Code in the Lakeflow Pipelines Editor builds a pipeline end to end: it edits source files, runs updates, and fixes errors from one prompt.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent](https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Genie Code's agentic capabilities for pipeline development:

1. From Lakeflow Pipelines Editor, open the Genie Code side panel by clicking ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) **Genie Code** in the upper-right corner of your workspace.
2. Enter a prompt for Genie Code. For example, you can ask it questions about your pipeline, such as “describe this pipeline”. You can also ask it to add new datasets, for example, "create silver\_sales\_data in a new file that reads from bronze\_sales\_data and cleans the data and adds useful quality expectations."

   Note

   Genie Code respects the user’s Unity Catalog permissions, so it can only access the data and pipeline source that you have access to.
3. As Genie Code generates its response, it often pauses to get your input:

   - For more complex tasks, Genie Code may create a step-by-step plan and ask clarifying questions. Answer its clarifying questions to help it hone its plan.
   - When Genie Code needs to run code or update a pipeline, it asks for your approval before proceeding. **Allow** or **Decline** its request. You can also select **Allow in this thread** (referring to the Genie Code conversation thread) or **Always allow**.

     Important

     Genie Code can generate and run code in your pipeline. While it has guardrails to prevent dangerous actions, there is still risk. You should only use it with data you trust, and you should review code before running it.
   - As Genie Code continues its work, you may be prompted to select **Continue** or **Reject.** Review its existing work, then select **Continue** to allow it to continue to its next steps or **Reject** to tell it to try something else.
   - To stop Genie Code while it is working, click the red ![Stop icon.](<../../_media/stopicon_65c8a2_2d575e.svg>).

Genie Code can create new files, generate text, queries, and code, run the files or pipelines, and access the output datasets to interpret the results.

Note

In order for Genie Code to continue its work and take next steps, you need to stay on the current tab that it is working in.

Tip

You can add instructions for Genie Code to use in most responses. For example, if you have code conventions you want to use, or preferred libraries to use, you can add these guidelines to instructions for Genie Code. You can also create [skills](<../../11_Genie/skills/_index.md>) to extend Genie Code with specialized capabilities for your domain-specific tasks. For more details and other tips, see [Tips to improve Genie Code responses](<../../11_Genie/tips.md>).
