---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/automate/05_View_jobs_as_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/automate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate job creation and management - View jobs as code

[← Get started with the Databricks REST API](<04_Get_started_with_the_Databricks_RE.md>) · [overview ↑](<_index.md>) · section 5/5 of [Automate job creation and management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Automate Lakeflow Jobs creation and management with the Databricks CLI, the Databricks SDKs, and the REST API, and view existing jobs as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/automate](https://learn.microsoft.com/en-us/azure/databricks/jobs/automate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From the Databricks workspace you can view the JSON, YAML, or Python representation of a job.

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines** and select a job.
2. Click the kebab to the left of the **Run now** button, then click **View as code**:

   ![View as code menu item](<../../_media/view_as_code_menu_35ecc7_29a3bf.png>)
3. Click **YAML**, **Python**, or **JSON** to view the job as code in that language.

   - For YAML, click **Copy**, then paste the code directly into [Declarative Automation Bundles configuration](<../../23_Developers/reference_7081ff/08_resources.md#resources>) `*.yaml` files to include the existing job in a bundle. You can also click **Edit** to modify the job's configuration in YAML instead of the UI.
   - For Python, choose **Databricks SDK** or **Declarative Automation Bundles**, then click **Copy**.
     - The Python code for the SDK can be used to create the job in notebooks or locally when using the [Databricks Python SDK](<../../23_Developers/sdk_python/_index.md>). See [Create a job using the Python SDK](#sdk).
     - The Python code for bundles can be used to include the job in a bundle using Python. See [Bundle configuration in Python](<../../23_Developers/python_f37fab/_index.md>).
   - For JSON, click **Copy** and use the code to create, update, or get the job using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), the [Databricks SDKs](<../../23_Developers/sdks.md>), or the [Databricks REST API](https://docs.databricks.com/api/workspace/introduction).

## Clean up

To delete any jobs you just created, run `databricks jobs delete <job-id>` from the Databricks CLI or delete the job directly from the Databricks workspace UI.

## Additional resources

- To learn more about the Databricks CLI, see [What is the Databricks CLI?](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and [Databricks CLI commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands) to learn about other command groups.
- To learn more about the Databricks SDK, see [Databricks SDKs](<../../23_Developers/sdks.md>).
- To learn more about CI/CD using Databricks refer to [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) and [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) for Databricks.
- For a comprehensive overview of all developer tooling, see [Developer tools use cases](<../../23_Developers/dev_tools.md>).
