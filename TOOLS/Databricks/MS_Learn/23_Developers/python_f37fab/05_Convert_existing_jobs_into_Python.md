---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/05_Convert_existing_jobs_into_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Convert existing jobs into Python

[← Update existing bundles](<04_Update_existing_bundles.md>) · [Create resources using metadata →](<06_Create_resources_using_metadata.md>) · section 5/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To convert existing jobs into Python, you can use the **View as code** feature. See [View jobs as code](<../../07_Data_Engineering/automate/_index.md>).

1. Open the page for the existing job in the Databricks workspace.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab to the left of the **Run now** button, then click **View as code**:

   ![View as code menu item](<../../_media/view_as_code_menu_35ecc7_29a3bf.png>)
3. Select **Python**, then **Declarative Automation Bundles**

   ![View as code, Python](<../../_media/view_as_code_python_f990d1_acf6e5.png>)
4. Click **Copy** and save the generated Python as a Python file in the resources folder of the bundle project.

   Tip

   You can also view and copy YAML for existing jobs and pipelines that you can paste directly into your bundle configuration YAML files.
