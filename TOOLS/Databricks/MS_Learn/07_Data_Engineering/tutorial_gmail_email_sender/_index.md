---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_gmail_email_sender"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Gmail email sender operator

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a python-run-function operator for Lakeflow Designer that sends a DataFrame as a CSV email attachment through Gmail SMTP, using secrets for credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you create a `python-run-function` operator for Lakeflow Designer that sends the contents of a DataFrame as a CSV attachment via Gmail. Use this example to learn how to build YAML-based operators that perform side effects, such as sending notifications or writing to external systems. To learn more, see [User-defined operators in Lakeflow Designer](<../user_operators/_index.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Write the `run()` function](<02_Step_2_Write_the_run_function.md>)
3. [Step 3: Test the function](<03_Step_3_Test_the_function.md>)
4. [Step 4: Build the YAML definition](<04_Step_4_Build_the_YAML_definition.md>)
